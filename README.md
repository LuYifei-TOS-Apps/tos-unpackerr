# Unpackerr for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Unpackerr from the desktop or visit `http://<NAS IP>:19250` on a trusted network. The first start creates the local `admin` account and writes its password in `.ui-login` in the application data directory. The file contains the username followed by a colon and the generated password. Keep this file private.

Place an archive inside a subfolder of `incoming`. Unpackerr watches that directory and writes files under `extracted`. The initial configuration retains the archives and the extracted files. Use the web interface to monitor the queue and manage settings. In Docker Manager, the NAS application data directory is the directory mounted at `/data`. Stop the service before backing up that directory. Use a trusted HTTPS reverse proxy for remote access.

[Upstream documentation](https://unpackerr.zip/) · [Upstream MIT license](https://github.com/Unpackerr/unpackerr/blob/v1.0.1/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面打开 Unpackerr，或在可信网络访问 `http://<NAS IP>:19250`。首次启动会生成本机 `admin` 账号的密码，保存在应用数据目录的 `.ui-login` 中。文件中冒号后为生成的密码，请妥善保管。

将压缩包放入 `incoming` 的子目录，应用会监看并自动解压至 `extracted`。初始配置保留原压缩包和解压文件。可在网页中查看队列和调整配置。Docker 管理器中挂载到 `/data` 的地址即应用数据目录。请停止服务后备份该目录。远程使用请通过可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
