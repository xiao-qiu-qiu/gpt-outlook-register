# Cloudflare 临时邮箱配置

WebUI 的「邮箱配置」支持对接
[`dreamhunter2333/cloudflare_temp_email`](https://github.com/dreamhunter2333/cloudflare_temp_email)
Worker。启用后，每个任务会创建独立邮箱并轮询验证码。

## Worker 前提

1. 在 Cloudflare 为基础域名启用 Email Routing，并把 Catch-all 投递到该 Worker。
2. Worker 的 `ADMIN_PASSWORDS` 至少包含一个管理员密码；WebUI 的「Admin Token」填其中一个值。
3. 若 Worker 配置了 `PASSWORDS`，将同一个站点访问密码填入「站点访问密码」。

默认接口为：

- `POST /admin/new_address`
- `GET /admin/mails?address=<email>`

新版本 Worker 也可将「读取邮件接口」设为 `/api/parsed_mails`。地址 JWT 会自动作为
`Authorization: Bearer` 发送。

## 随机二级域名

勾选「使用随机二级域名」会在创建接口发送：

```json
{
  "enableRandomSubdomain": true
}
```

Worker 需要设置：

```toml
RANDOM_SUBDOMAIN_DOMAINS = ["example.com"]
RANDOM_SUBDOMAIN_LENGTH = 8
```

此外，基础域名每一条 MX 记录都要复制为 `*.example.com` 的通配 MX 记录，保留原本的
优先级和目标。仅创建 Worker 或基础域名 Catch-all 不会让随机子域名自动收信。

## 验证

保存设置后点击「测试 CF 连通性」。测试会创建一个新地址并验证管理接口鉴权；它不代表
外部邮件已经成功投递。请再从普通邮箱向该地址发送一封测试邮件，确认 Worker 能收到。
