# GitHub 发布说明

## 仓库

目标仓库：[TheDustJa/gpt-outlook-register](https://github.com/TheDustJa/gpt-outlook-register)

## 借鉴项目

本项目整理发布时标注借鉴项目：[Regert888/gpt-outlook-register](https://github.com/Regert888/gpt-outlook-register)。

## 本次发布调整

- 将 WebUI 打开界面的 QQ 群弹窗群号统一为 `1056903023`。
- 保留 Outlook 注册、Agent Identity auth.json 留存、SUB2API 自动导出等功能代码。
- 发布副本已移除本地运行数据、账号池、数据库、密钥配置、测试账号产物和日志。
- `.gitignore` 已覆盖 `data/`、`progress.md`、运行日志、账号 JSON、环境变量文件等本地敏感数据。

## 敏感数据处理

发布目录不包含以下内容：

- WebUI 数据库与 WAL/SHM 文件。
- SUB2API Admin API Key、CPA 管理密钥等面板密钥。
- Outlook 账号池、注册成功账号凭证、auth.json 私钥产物。
- 本地运行日志与测试记录。

## 启动方式

```bash
pip install -r requirements.txt
python start_webui.py
```

默认访问：`http://127.0.0.1:8765/`。
