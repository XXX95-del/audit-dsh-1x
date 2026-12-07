# 安装与配置

## 前置条件

- DSH 1.x（profile 层栈与 `dsh.bundle.patch` 支持；`dsh plugin --profile <p> add <spec>` 可用）；
- Node.js ≥ 20；
- pnpm（`dsh plugin` 内部转发 pnpm；`npm i -g pnpm` 即可）。

## 安装

```sh
npm i -g pnpm
dsh plugin --profile <profile> add ./audit-dsh-1x-0.1.0.tgz
```

> `<profile>` 是你使用的 DSH profile 名（例如 `main` 或 `default`；`dsh plugin --profile <p> list`
> 可以看到已装插件）。tarball 的相对路径以你执行命令的目录为锚点解析。

安装后：

1. `dsh.profile.bundles` 里出现并挂载了 `audit-engine` 行（来自 `cordis.patch.yml`）；
2. 启动会话后，`audit_run` 工具出现在工具注册表中。

## License token

购买后拿到 `license.token`（`base64url(payload).base64url(signature)`）。它放在三个位置之一即可：

| 方式 | 做法 |
| --- | --- |
| 文件（推荐） | 放到包目录旁：`<profile 的 node_modules>/audit-dsh-1x/license.token` |
| 环境变量 | `AUDIT_LICENSE_TOKEN=<token 字符串>` |
| 文件路径 | `AUDIT_LICENSE_FILE=/abs/path/license.token` |

强制校验：`AUDIT_LICENSE_REQUIRED=1`（无有效 token 时 `audit_run` 直接拒绝）。

在 preset 的 `audit-engine` 行里覆盖也可以：

```yaml
config:
  license:
    required: true
```

行为约定：

- 无 token 且未强制 → 依赖包内嵌入的公钥校验；token 无效/过期 → `LicenseError`，**永远报错，不静默降级**；
- 默认 30 天有效期（包月订阅）——过期即拒（`LicenseError: expired`），续费后发新 token 恢复；
- 续费走购买页：<https://maijian-audit.pages.dev>

## 使用

在 DSH 会话里对 agent 说「审计这个目录」，或直接调用：

```text
audit_run({ target: "contracts/Foo.sol" })
```

返回：文件名、行号、类型、证据、修复建议，以及 `attestId` 与 `payloadHash`（用于回放复验）。

## 排错

| 现象 | 原因 / 处理 |
| --- | --- |
| `Cannot find module` / 挂载失败 | 确认装的是 tarball 且 `dsh plugin add` 成功；`dsh plugin --profile <p> list` 检查 |
| `dsh plugin` 报 pnpm 不存在 | `npm i -g pnpm` 后重试 |
| `LicenseError: missing` | token 未放/放错位置；按上表三选一 |
| `LicenseError: expired` | token 已过期；续费后换新 token |
| `LicenseError: machine` | token 绑定机器指纹不符（企业绑定 token 才有此字段） |
| `audit_run` 不出现 | profile 未启用到该层；确认 `dsh.profile.bundles` 含 `audit-engine`，重启会话 |
