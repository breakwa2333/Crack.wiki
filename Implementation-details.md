### English
* Build
  * Crack is built using Python3.7. The project uses only the official Python standard library to ensure its security, reliability, and maintainability.
* Transport Security
  * Crack currently only supports the use of TLS1.2 (RFC5246) and TLS1.3 (RFC8446) to ensure data transmission security. Crack supports protocol negotiation (the latest and most secure protocol is automatically selected. For security reasons, the minimum TLS version is limited to TLS1.2). After the handshake, standard TLS encrypted transmission is used without additional encryption. For secure client, the certificate authentication is enforced and the domain name (IP) is matched. If it fails, the connection will be disconnected directly. Crack supports the use of self-signed certificates (easy for users without domain names), but you need to import the self-signed root certificate to the local client for use (the certificate is not installed locally, so it will not affect the security of other applications) Same security as CA.
* Verification
  * After connecting to the server and handshaking successfully, the client will send a set of UUIDs to the server and confirm the success, and then proceed to the next data exchange. If the confirmation fails, the server directly disconnects.
### 中文简体
* 构建
  * Crack使用Python3.7构建。项目仅使用Python官方标准库，以此保证其安全性，可靠性和可维护性。
* 传输安全
  * Crack目前仅支持使用TLS1.2(RFC5246)和TLS1.3(RFC8446)保障数据传输安全，Crack支持协议协商(自动选择最新最安全的协议，出于安全考虑最低TLS版本限制为TLS1.2)。握手后将使用标准TLS加密传输方式，无额外加密。出于安全Crack客户端强制证书认证，并验证域名(IP)是否匹配，如失败将直接断开连接。Crack支持使用自签证书(方便无域名用户使用)，但是需将自签根证书导入到本地客户端方可使用(证书并未安装到本地，因此不会影响其他应用的安全），该方法提供与CA相同的安全性。
* 认证
  * 连接服务器并握手成功后，客户端将发送一组UUID至服务器，确认成功将进行下一步数据交换，如确认失败服务器直接断开连接。