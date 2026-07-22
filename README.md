# gpt-outlook-register

基于 [Regert888/gpt-outlook-register](https://github.com/Regert888/gpt-outlook-register) 整理调整的 Outlook 注册与账号导出工具。

## 项目功能

- 支持 Outlook 账号批量导入与自动注册流程。
- 支持对接 `cloudflare_temp_email` 自建临时邮箱 Worker。
- 支持 WebUI 可视化操作，包含账号池、注册任务、运行日志和导出配置。
- 支持注册成功后生成 Agent Identity，并留存 Codex CLI 可用的 `auth.json` 信息。
- 支持将注册成功的账号信息自动推送到 SUB2API。
- 支持 SUB2API 免验证码模式所需账号格式，方便后续直接接入使用。

## 使用方式

```bash
pip install -r requirements.txt
python start_webui.py
```

默认访问：

```text
http://127.0.0.1:8765/
```

Cloudflare 临时邮箱的 Worker、随机二级域名与通配 MX 配置见
[docs/cloudflare-temp-email.md](docs/cloudflare-temp-email.md)。

## SUB2API 导出

在 WebUI 中配置 SUB2API 地址和 Admin API Key 后，注册成功的账号可以自动导出到 SUB2API，并按免验证码模式所需字段写入。

发布版本已清理本地测试账号、密钥、数据库、日志和运行缓存；实际使用时请在本地 WebUI 中重新填写自己的配置。

## 交流群

QQ群：`1056903023`

![AI大模型交流群](assets/ai-model-qq-group-qrcode.jpg)
