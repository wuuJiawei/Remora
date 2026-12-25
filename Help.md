# Remora 使用帮助 · Support

Mac App Store 版 · macOS 14 或更高版本 · macOS 14 or later

[联系开发者 · Email support](mailto:wujiawei0926@gmail.com) · [隐私政策 · Privacy Policy](Privacy.md)

## 简体中文

1. **首次连接**　选择「新建 SSH 连接」，输入你有权访问的主机、端口和用户名。使用密码或点「选择」指定私钥。首次连接前向管理员核实主机指纹。如果后续指纹意外改变，请停止并核实。
2. **传输文件**　连接后打开文件管理器。下载位置可在设置中选择。若文件或目录已移动，请重新选择以恢复授权。从其他版本迁移时，先导出不含密码的主机列表，再在商店版导入并重新选择私钥。
3. **自带模型**　可在设置的 AI 页面填写服务地址、模型标识与 API 密钥。请使用自己有权调用的服务。Remora 不提供推理额度。发送前请核对接收方及附带的内容。连接服务器不需要模型。
4. **排障**　连接超时请检查网络、端口和服务端访问策略。认证失败请确认用户名、密钥或密码。遇到问题请邮件发送 macOS 和 Remora 版本、复现步骤及脱敏后的报错，不要发送服务器凭据或原始日志。

## English

1. **Connect.** Choose New SSH Connection and enter the host, port and username for a server you are authorized to use. Enter a password or choose a private key. Verify the host fingerprint with the administrator. Stop if a fingerprint changes unexpectedly.
2. **Transfer files.** Open the file manager after connecting. Choose a download folder in Settings. If a key or folder moves, choose it again to grant access. To migrate, export hosts without passwords, import them in the store edition and select the key files again.
3. **Bring your own model.** In Settings → AI, enter an authorized endpoint, model ID and API key. Remora does not provide inference credits. Check the destination and context before sending. SSH works without a model.
4. **Troubleshoot.** For timeouts, check network access, port and server policy. For authentication failures, check your username and credentials. Email the macOS and Remora versions, steps to reproduce and a redacted error. Omit credentials and raw logs.

[wujiawei0926@gmail.com](mailto:wujiawei0926@gmail.com)
