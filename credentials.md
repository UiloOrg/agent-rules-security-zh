---
name: security-credentials
description: '在改凭据、环境变量注入、密钥存储，或记录/读取账号密码与个人隐私信息时使用。'
---

# 凭据与密钥

## 适用

新增/轮换 SMTP、数据库、JWT、PAT、签名密钥等凭据，或调整后端启动脚本时先读。

## 关键结论

仓库零明文；本机 macOS 用系统钥匙串（条目命名 `<前缀>-<用途>`）+ 启动包装脚本注入环境变量；CI 与生产用平台密钥注入，不用系统钥匙串；代码只读 `process.env`；个人身份 PII/实名证件只存本机钥匙串或受控系统，不入库、不进文档/日志/遥测/会话（账号密码哈希/2FA 服务端密钥属服务端账号数据，另行管理）；文档只记元数据。

## 分层与优先级

1. 进程已有环境变量（CI/编排注入）最高，直接使用。
2. 本机 macOS：系统钥匙串条目，由启动包装脚本注入。
3. 兜底：同目录 `.env*.local`（已忽略不提交；开发 `.env.dev`/`.env.dev.local`，生产 `.env`/`.env.local`，不带 `.local` 仅非敏感默认值可提交，未指定环境默认生产）。
4. 任何一层都不得把明文写进仓库、日志、错误响应或前端。

Node 的 `--env-file` 不会覆盖已存在的环境变量，因此包装脚本注入的值优先于 `.env*.local`，兜底不会反向顶掉系统钥匙串。

## 命名约定

系统钥匙串条目 `-s`（service）统一 `<前缀>-<用途>`，`-a`（account）默认为 `$USER`。

个人实名、证件号等多字段条目：`-s` 仍为 `<前缀>-<用途>`，`-a` 用字段名（如 `realname`、`id-number`），同一服务下按字段拆分，不与 `$USER` 混放。

| 用途             | service              | 环境变量       |
| ---------------- | -------------------- | -------------- |
| 事务邮件 SMTP    | `<前缀>-smtp`        | `SMTP_PASS`    |
| 数据库           | `<前缀>-db`          | `DATABASE_URL` |
| JWT 签名         | `<前缀>-jwt`         | `JWT_SECRET`   |
| 代码托管 PAT     | `<前缀>-scm`         | `<SCM_TOKEN>`  |
| 包仓库令牌       | `<前缀>-npm`         | `NPM_TOKEN`    |
| Ed25519 发布私钥 | `<前缀>-release-key` | 由签名脚本读取 |

签名密钥的生成、备份与轮换以《安全基线》为准（离线/密码管理器备份，不入 CI 明文）。

## 本地代码托管远端操作

临时需要 REST API 权限（删除/改名仓库、改仓库设置、转移仓库）时，从系统钥匙串现取令牌，只在单条命令内使用：

```bash
TOK=$(security find-generic-password -s <令牌服务名> -w)

# 先验证身份与权限是否可用；认证头经 stdin 传给 curl（-K -），不进入命令行参数
printf 'header = "Authorization: Bearer %s"\n' "$TOK" | curl -s -K - <API 基地址>/user

# 例：删除仓库（204 成功，404 不存在或无权限）
printf 'header = "Authorization: Bearer %s"\n' "$TOK" | curl -s -K - -o /dev/null \
  -w '%{http_code}\n' -X DELETE <API 基地址>/repos/<owner>/<repo>
```

- 凭据只存在于当前 shell 变量，禁止 `echo $TOK`、`set -x`、重定向到文件或写进脚本；不得把令牌放进命令行参数（`curl -H` 等参数会在进程运行期间被 `ps` 看到）；认证头用 `curl -K -` 从 stdin 或临时 fd 读取；操作完关闭该 shell 即可。
- 权限：细粒度个人访问令牌需对目标仓授予管理写权限（删库/改设置）；只读写代码给内容读写权限即可。`GET` 返回 200 但 `DELETE` 返回 403/404，即权限不足，应到令牌页面补权限，不得换用其他凭据绕过。
- `git push/pull` 走 SSH，令牌仅用于 REST API 调用，不配置到 Git 凭据助手。
- 轮换或失效时交互重录，再重复上面的验证命令：`security add-generic-password -U -s <令牌服务名> -a "$USER" -w`。
- 非 macOS 用环境变量；CI 用平台 Secret 注入，禁止把令牌提交到仓库或写进日志。

## 存入（macOS 系统钥匙串）

```bash
# 交互输入密码：不落 shell history、不出现在 ps
security add-generic-password -U -s <服务名> -a "$USER" -w
```

- `-U`：条目已存在时覆盖更新；新建时等价于 `add`。
- `-w` 不带值：由终端提示输入，避免 `-w "$SECRET"` 进入历史记录与进程列表。
- 默认写入登录钥匙串（本机、受登录密码保护）；不要导出成明文文件再导入。
- 首次被读取时系统会弹「允许访问」，选择「始终允许」；需要限定调用方时用 `-T /path/to/executable`。

核验（只列元数据，不回显密码）：

```bash
security find-generic-password -s <服务名> -a "$USER"
```

## 读取与注入

业务代码只读 `process.env`，不调用 `security`：系统钥匙串在无人值守/锁屏/SSH 场景可能弹窗或阻塞，放进请求链会拖垮服务。

在启动入口统一注入（本机开发用包装脚本，示例落地为服务端启动包装脚本）：

```js
#!/usr/bin/env node
import { execFileSync, spawn } from 'node:child_process';

const registry = { '<服务名>': '<ENV_NAME>' };

for (const [service, name] of Object.entries(registry)) {
  if (process.env[name] || process.platform !== 'darwin') continue;
  try {
    const value = execFileSync(
      'security',
      ['find-generic-password', '-s', service, '-a', process.env.USER, '-w'],
      { encoding: 'utf8' },
    ).trim();
    if (value) process.env[name] = value;
  } catch {
    /* 未录入时静默跳过，交给 .env*.local 兜底 */
  }
}

const child = spawn(process.execPath, process.argv.slice(2), { stdio: 'inherit' });
child.on('exit', (code) => process.exit(code ?? 1));
```

脚本接入方式（示例，按项目实际启动脚本改造）：

```json
"dev": "node <启动包装脚本> --watch --env-file-if-exists=.env.dev --env-file-if-exists=.env.dev.local -r ts-node/register src/main.ts"
```

规则：

- 包装脚本只做「读系统钥匙串 → 设环境变量 → exec」，不含业务判断。
- 读取失败视为「未配置」并继续，由 `.env*.local` 或启动时校验决定是否失败；不得静默用空密码发信。
- 多凭据集中在一张 registry 表里，新增条目只改表，不散落在各脚本。

## 管理

| 操作     | 命令                                                       |
| -------- | ---------------------------------------------------------- |
| 查看条目 | `security find-generic-password -s <服务名> -a "$USER"`    |
| 读取值   | `security find-generic-password -s <服务名> -a "$USER" -w` |
| 更新     | 重复执行 `add-generic-password -U … -w`（交互输入新值）    |
| 删除     | `security delete-generic-password -s <服务名> -a "$USER"`  |
| 换机迁移 | 在新机器重新录入，不从旧机器导出明文                       |
| 备份     | 依赖系统加密与系统备份；不要额外导出到仓库或云盘明文       |

- 一台机器一个账号一份条目；不要用 `$USER` 之外的可预测账号名区分环境，环境差异用 service（如 `<前缀>-smtp-dev`）。
- `.env*.local` 与系统钥匙串同时存在时，系统钥匙串生效；确认切换后删除本地明文，避免双源。
- 团队共享凭据走团队密码管理器或 CI Secret，不共享个人系统钥匙串条目。

## 记录与代理使用

- 文档、状态表、工单只记录元数据：service、account、用途、是否已存与日期；禁止写值、片段、掩码值或截图。
- 代理/自动化读取用 `security find-generic-password -s <service> -a <account> -w`，结果只进进程内变量并立即使用；不打印、不写临时文件、不拼进命令行参数或 URL。
- 不得要求用户在对话中发送密码、证件号或验证码（会留会话记录）；让用户交互写入钥匙串，或由本机设备读取后即时使用。
- 验证码、一次性令牌只在当次操作内使用，用完即弃，不记录、不回显、不写入文档或日志。
- 实名、证件号、人脸等个人身份 PII 只存本机钥匙串或受控系统，不入库、不进文档/日志/遥测/会话；刷脸、人脸核验由本人操作，不得代做。
- 输出前检查：提交、发布或报告前确认不含凭据或证件值；示例只用占位符。
- 按需取用：凭据集中登记在一张登记表（用途 → service/account 或存放位置），按用途只读所需条目，不遍历导出。

## 轮换与泄露处置

1. 先在签发方吊销/重置（例如邮件服务后台重新生成独立密码）。
2. 用 `-U` 覆盖系统钥匙串条目，同步更新需要 `.env*.local` 的机器（Linux/CI）。
3. 重启服务并用一次真实发信验证，确认旧凭据已失效。
4. 泄露时追加：检查 shell history、终端录屏、日志与测试报告，清理包含明文的临时文件；必要时轮换同一服务下的关联密钥。

## 非 macOS 与生产

**线上不采用系统钥匙串方案。** 它只在「已登录、可解锁」的本机开发环境有效：服务器没有图形登录会话，重启/锁屏后无法解锁，也没有多实例共享、集中轮换与访问审计能力。

| 环境       | 做法                                                                        |
| ---------- | --------------------------------------------------------------------------- |
| Linux 桌面 | `secret-tool` 存取，条目名使用 `<前缀>-<用途>`；读取用 `secret-tool lookup` |
| Windows    | Credential Manager（`cmdkey`）或 DPAPI 加密文件；不把 `.env*.local` 提交    |
| CI         | 平台 Secret，运行时注入环境变量                                             |
| 生产服务器 | systemd `EnvironmentFile`、Docker/K8s Secret 或云密钥管理服务，见下         |

线上注入方式的取舍：

- **systemd**：独立环境文件，属主为服务用户、权限仅服务用户与组可读，由部署流程写入，不进镜像、不进仓库。
- **Docker**：`secrets` 挂载到运行时路径，入口脚本读文件后 `export`；`compose` 的 `env_file` 只放非敏感默认值。
- **Kubernetes**：`Secret` 经 `envFrom` / `valueFrom.secretKeyRef` 注入，配合 RBAC 限制读取，避免 `kubectl describe` 暴露。
- **云厂商**：接 KMS / Secrets Manager，启动时拉取并短缓存，轮换由平台统一完成。

无论哪种方式，应用侧始终只读 `process.env`；启动时对必填凭据做 fail-fast 校验（缺失即拒绝启动），不允许用空值继续发信。

## 禁止事项

- 禁止把密码、令牌作为命令行参数（`ps` 可见）或写进 `Dockerfile`、CI 日志、构建产物。
- 禁止 `set -x`、`echo $SECRET`、把凭据拼进错误信息或遥测。
- 禁止在仓库任何文件（含测试固定数据、文档示例、截图）出现真实凭据；示例只用占位符。
- 禁止长期双源：系统钥匙串与 `.env*.local` 同时存在真实值时，必须收敛到一处。
- 禁止把密码、证件号、验证码写入文档、状态表、提交信息、会话消息或截图。
- 禁止代理在会话中索取密码或验证码明文，或把读取到的值打印到终端与工具输出。
- 凭据/敏感信息不上行、不写服务端/错误上报/渲染端/仓库；本地测试日志与报告可按项目规则保留测试凭据（详见《安全与签名》），但严禁发往远端、落库、回显到用户可见输出或进入仓库。

## 验证清单

1. `security find-generic-password -s <服务名> -a "$USER" -w` 返回值非空，且不打印到日志。
2. 启动后进程环境存在对应环境变量（用 `ps eww` 或代码内断言，避免打印值）。
3. `git grep -n "<ENV_NAME>="` 只命中 `.env*` 占位与文档示例。
4. 删除系统钥匙串条目后，开发环境按预期走 `.env*.local` 兜底而不是崩溃。
5. 代码托管远端操作前用身份查询接口验证令牌有效，且 shell 历史、进程命令行参数、临时文件均无明文令牌。
6. 状态文档只写不可逆内部标识或 service/account 与状态；会话、日志与仓库检索不到凭据、证件号、验证码明文。
