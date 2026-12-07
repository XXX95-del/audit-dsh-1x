# 代码审计引擎 · Deterministic Code Audit Engine (DSH Plugin)

English summary: a closed-source DSH plugin that registers the `audit_run` tool. Same source
produces the same findings; every run yields a provable attestation (`attestId` + `payloadHash`)
and replays with zero model calls. The LLM only proposes (recall); deterministic signatures
arbitrate. Solidity and JavaScript/TypeScript. Paid product, BYOK — models are not included.

[中文](#中文) · [Install](#install) · [License](#license--purchasing)

## English summary

- **What it is**: DSH plugin (`dsh.bundle.patch`) that adds the `audit_run` tool to DeepSeek
  Harness. Deterministic audit pipeline — signature scan + deterministic verification +
  arbitration — for Solidity smart contracts and JavaScript/TypeScript apps.
- **Determinism**: same corpus → identical `payloadHash` across runs (5 rounds verified);
  replay makes 0 model calls and reproduces byte-identical evidence.
- **Attestation**: every run produces `attestId` + `payloadHash`, so a conclusion can be
  re-verified offline later.
- **Measured** (v0.1.0): 132/134 = 98.5% contract-level type coverage on a 134-contract labeled
  set (full-stack mode, i.e. with model proposals); 4 known design trade-offs and 0 unexplained
  false positives on 20 production contracts (2,693 lines).
- **Commercial, closed-source**: Ed25519-signed license token; ¥145/month subscription;
  models are BYOK (bring your own provider key).
- **Compatibility**: DSH 1.x, Node.js ≥ 20, pnpm (used by `dsh plugin`).

---

## 中文

代码审计引擎：同一份源码 → 同样的结论 + 可举证的存证。确定性裁决，LLM 只负责提案，回放零模型调用。

面向 Solidity 智能合约与 JavaScript 应用的闭源审计引擎，以 DSH 插件（`audit_run` 工具）交付。
每一条保留结论都带行号与证据；每次审计都产出 `attestId` 与 `payloadHash`，可回放、可复验。

### Install

```sh
# dsh plugin 是 pnpm 转发器；没有 pnpm 先装
npm i -g pnpm

dsh plugin --profile <profile> add ./audit-dsh-1x-0.1.0.tgz
```

包声明了 `dsh.bundle.patch`，`dsh plugin add` 会把它并入 profile 的层栈，`audit-engine` 行在
boot 时挂载，`audit_run` 随后出现在宿主工具注册表里。想只挂在单个会话而不是整个 profile，
把同一行写进 agent preset：

```yaml
- id: audit-engine
  name: '@corp/audit-dsh-1x'
```

### 用法

装好之后，在 DSH 会话里让 agent「审计这个目录」，或直接调用工具：

```text
audit_run({ target: "contracts/Foo.sol" })
```

工具返回结构化结论：文件名、行号、类型、证据、修复建议；每次运行附带 `attestId` 与
`payloadHash`。

### License 与购买

- 闭源商用；Ed25519 签名的 license token（`base64url(payload).base64url(sig)`）。
- **¥145/月 · 包月订阅**（按月续费，不买断）；订阅期内可用全部能力并免费获得新版本。
- **不含模型**（BYOK）：模型由用户自己提供——在 DSH 设置里选自己的 provider/key，模型成本自担。
- 购买与安装包下载：<https://maijian-audit.pages.dev>

token 放置方式（任选其一）：

1. 放在包目录旁，命名 `license.token`；
2. 环境变量 `AUDIT_LICENSE_TOKEN`（token 字符串）或 `AUDIT_LICENSE_FILE`（token 文件路径）；
3. preset 行的 `config.license` 覆盖前两者。

`AUDIT_LICENSE_REQUIRED=1` 时无有效 token 直接拒绝；token 存在但无效永远是报错，不会静默降级。
token 默认 30 天有效期，过期即拒（`LicenseError: expired`），续费后发新 token 恢复。

### 兼容性

| 项 | 要求 |
| --- | --- |
| DSH | 1.x（profile 层栈，`dsh.bundle.patch`） |
| Node.js | ≥ 20 |
| pnpm | 需要（`dsh plugin` 内部转发 pnpm） |
| 模型 | BYOK，用户自备 provider/key |

### 实测数据（截至 v0.1.0）

| 指标 | 结果 |
| --- | --- |
| 标注集（134 个合约）合约级类型覆盖 | 132 / 134 = 98.5%（全栈口径） |
| 生产合约（20 个、2,693 行） | 可见 4 条已知设计取舍，0 条未解释误报 |
| 确定性层可复现性 | 同一语料 5 轮 `payloadHash` 逐轮相同 |
| 回放 | 0 模型调用，`payloadHash` 与当时一致 |

口径说明：98.5% 为「合约级类型覆盖」——合约里被标注的类型出现在结论中即命中，多报不计误报；
它衡量召回面，不代表每条结论都精确。

### 文件说明

- `releases/audit-dsh-1x-0.1.0.tgz` —— 可安装的 npm 格式包（混淆后的闭源构建，SHA-256 见 `CHANGELOG.md`）；
- `docs/install.md` —— 安装、token 配置与排错；
- `LICENSE.md` —— 商用许可条款。

## License / purchasing

Proprietary, commercial. Usage requires a valid, unexpired license token; redistribution of the
package binaries is not permitted. See [LICENSE.md](LICENSE.md). Purchase via
<https://maijian-audit.pages.dev>.
