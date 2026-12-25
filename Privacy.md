# Remora 隐私政策 · Privacy Policy

Mac App Store 版 · Mac App Store edition · 2026-12-25

[使用帮助与联系 · Support](Help.md)

## 简体中文

Remora 是由 Javeys Wuu 开发的 macOS 远程连接工具。无需注册 Remora 账号。开发者不运营连接中转服务器，不通过应用收集使用统计、展示广告或跟踪你。

**连接与传输。** 你选择的服务器或跳板机会收到建立连接所需的网络与认证信息，以及你发送的命令和文件。远端操作和资源监控会向目标主机发送请求。私钥在本机用于签名。远端管理员可能记录连接和操作，请仅连接你有权使用的服务器。

**本机存储。** 主机、用户名、指纹、偏好、文件授权和诊断日志保存在本机。日志可能含主机地址、用户名、文件路径及错误详情。选择保存的密码和模型 API 密钥使用 macOS 钥匙串。导出连接时，如选择包含密码，导出文件会含明文密码，请妥善保管。

**可选的模型连接。** Remora 不提供模型、密钥或推理服务器。你可以配置自己的 API 地址、模型和密钥。每次确认发送后，应用会直接向指定服务发送请求、会话信息（可能含主机名称）、对话上下文和认证密钥。仅在开启相应选项时附加工作目录或近期终端输出。请勿发送机密信息。服务商可能在其他国家或地区处理或保留数据，具体取决于你的配置、协议及其隐私政策。取消发送或在设置中关闭 Terminal AI 可停止新的请求。拒绝发送不影响 SSH 和文件传输。

**管理和删除。** 可在应用中删除主机、取消保存密码、清空模型密钥。退出应用后可在 Mac 上清理应用容器及钥匙串中的相关项目。下载和导出的文件需单独删除。远端数据请联系对应服务商或管理员处理。外部帮助链接由 GitHub 托管，访问时适用其隐私政策。

**联系。** 你主动通过邮件提供的信息仅用于处理请求，按解决问题及法定义务所需的期限保留。请勿发送密码、私钥或未脱敏的日志。有关查阅、更正、删除或隐私问题，请联系 [wujiawei0926@gmail.com](mailto:wujiawei0926@gmail.com)。更新将在此页公布。

## English

Remora is a macOS remote access client developed by Javeys Wuu. No Remora account is required. The developer does not relay your connections, collect usage analytics through the app, display ads or track you.

**Connections and transfers.** Your selected servers and gateways receive network and authentication information, commands and files. Remote operations and resource monitoring send requests to the selected host. Private keys are used locally for signing. Administrators may log connections and activity. Only use systems you are authorized to access.

**On your Mac.** Hosts, usernames, fingerprints, preferences, file permissions and diagnostics are stored locally. Logs may include host addresses, usernames, paths and errors. Saved passwords and model API keys use macOS Keychain. If you explicitly include passwords in an export, the exported file contains readable passwords. Protect that file.

**Optional model access.** Remora supplies no models, keys or inference servers. You configure an endpoint, model and API key. After you confirm each send, the app contacts that endpoint directly with the request, session details (which can include a host name), conversation context and your key for authentication. The working directory and recent output are included only if enabled. Keep secrets out of prompts and output. Your provider may process or retain data in another jurisdiction under its terms and privacy policy. Cancel the send or disable Terminal AI in Settings to prevent new requests. SSH and file transfers work independently.

**Your controls.** Remove hosts, disable password saving or clear the model key in the app. After quitting, you can remove the app’s local container and related Keychain items. Delete downloads and exports separately. Contact your provider or administrator about remote data. External help pages are hosted by GitHub and subject to its privacy policy.

**Contact.** Information you voluntarily email is used to handle your request and retained as needed for resolution and legal obligations. Never send passwords, private keys or unredacted logs. For access, corrections, deletion or privacy questions, contact [wujiawei0926@gmail.com](mailto:wujiawei0926@gmail.com). Updates appear on this page.
