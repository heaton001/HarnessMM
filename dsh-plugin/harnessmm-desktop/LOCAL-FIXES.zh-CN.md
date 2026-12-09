# 本机适配改动（fork 固化）

这份 fork 相对上游 `YuhuaJiang2002/HarnessMM` 多了两处**必需**改动。它们在 DeepSeek Harness
桌面版（DSH `0.2.2-rc.5`，Windows，dsh-ops 工具集）上实测验证过；没有这两处，插件能声明动作库、
能判定守卫、能发出替换调用，但**每次替换都会被宿主侧拦下**。

## 1. `lib/controller.mjs` — 承认 `ops_bash`

```js
export const SHELL_TOOLS = new Set(['bash', 'pwsh', 'ops_bash']);
```

该 profile 的 `include:tool-bash` / `include:tool-pwsh` 都是 `enabled=false`，真正的 shell 工具是
dsh-ops 提供的 `ops_bash`。`SHELL_TOOLS` 只影响 receipt 的 exit code 推定与 `shellTools` 过滤，
**不限制候选可用的工具名**；不加它，`ops_bash` 的收据拿不到 `exit_code`，`guard.exit_code` 永远判不过。

## 2. `lib/index.js` — 桥接宿主的两套会话身份

### 症状

```
Error: HarnessMM rejected a substituted call: no active executable decision graph for this substitution
```

收据里 `bank` → `decision(commit)` → `substitution-issued` 齐全，紧接着一条 `dispatch-rejected`。

### 根因（实测取证）

同一会话，宿主在两个边界给出**不同**的会话标识：

| 边界 | 字段 | 实测值形态 |
| --- | --- | --- |
| `llm/stream` | `options.sessionId` | `h:session:<sha256>` |
| `tools/execute` | `exec.agent.id` = `exec.agent.session.id` | `session-<uuid>` |

`tools/execute` 的载荷键为
`token, callId, rootCallId, name, signal, agent, toolSet, deferContext, concludeTurn, arguments`；
其中 `rootCallId == callId == chisel_…`（不是原始 root 调用 id，不能当桥）。从载荷深度 4 扫描
580 个节点，`h:session:` 前缀命中 **0** —— 执行侧根本拿不到边界侧的会话键。

原版 `storeFor(sessionId)` 按字符串分会话存动作库，于是「写图的 store」和「查图的 store」是两个，
守卫自然找不到图。

### 修法

1. `storeFor` 前加 `sessionAliases` 与 `adoptSessionKey(execKey, authorKey)`，key 先过别名再查/建 store。
2. `tools/execute` 守卫前：若本 store 的 `turn.pending` 不含该 `call.id`，遍历 `sessions` 找
   `turn.pending.has(call.id)` 的**作者 store**，命中才采纳别名并改用它。铸造出的 call id
   （bank sha256 + 候选字母）是两侧唯一共享的身份；**没有被任何 live turn 授权过的 id 依旧拒绝**。
3. `harnessmm_status` 的计数改走 `storeFor(...)`，与上面同一套解析。

候选归属、工具名、字面 JSON 参数的逐字校验全部保留，未放宽任何安全条件。

## 3. 安装注意：`link:` 装法不继承宿主 peer

用 `link:` 指向外部目录安装时，Node 按真实路径解析模块，不走宿主的 peer 注入，会报：

```
ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/schemastery' imported from ...\lib\index.js
```

在插件包内建一个 junction 即可（不改 profile、不用 `file:`）：

```
node_modules\@deepseek-ai\schemastery
  → <DSH 安装目录>\resources\app\dsh\node_modules\@deepseek-ai\schemastery
```

## 4. 验证方式与结果

```bash
node --test test/controller.test.mjs   # 32 pass / 0 fail
node --test test/host.test.mjs         # 20 pass / 0 fail
```

真实会话端到端：

- 单步：root `echo HMM-ROOT7-OK` → 插件直发 `chisel_…_A`（`echo HMM-FAST7-OK`），exit 0；
  证书 `valid_substitution:true`、`selector:"deterministic"`、`control_usage` 全 0、
  `amount_substituted_slow_callbacks:1`。
- 两步链式：root → A → B 连续两次替换落地，中间零模型回调。
- `harnessmm_status`：`banks_authored:2, substitutions_issued:3, substitutions_certified:3,
  boundary_errors:0, dispatch_rejections:0`。

收据默认落 `<DSH_HOME>/harnessmm/receipts.jsonl`。

## 5. 跟随上游更新时

这两处是有意保留的本地差异。合并上游后请确认：

- `SHELL_TOOLS` 仍含 `ops_bash`；
- `storeFor` 仍先过 `sessionAliases`，且 `tools/execute` 仍按 `call.id` 反查作者 store。

若上游自己修了双会话身份问题，可以删掉本地桥接，但要先在真实会话里跑一次单步 + 链式验证再删。