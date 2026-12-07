# curl

```
--request, -X, --url, -H, --header, -d, --data, --data-raw, --data-binary, --json, -o, --output, -O, --remote-name, -L, --location, -I, --head, -v, --verbose, -s, --silent, -S, --show-error, -u, --user, -A, --user-agent, -e, --referer, -b, --cookie, -c, --cookie-jar, -x, --proxy, --connect-timeout, --max-time, --retry, --retry-delay, -k, --insecure, -f, --fail, -F, --form, -T, --upload-file, -G, --get, -C, --continue-at, --compressed, --http1.1, --http2, --http3, --cacert, --cert, --key, --interface, --ipv4, --ipv6, --help, --version
```

## --request / -X

**功能：** 指定 HTTP 请求方法。

**基本语法：**
```bash
curl -X METHOD URL
```

**说明：**
- 常见方法：`GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`。
- 默认使用 `GET` 请求。
- 该参数只改变请求方法，不会自动生成对应的请求数据。

---

## --url

**功能：** 指定请求目标 URL。

**基本语法：**
```bash
curl --url URL
```

**说明：**
- 可以指定 HTTP、HTTPS、FTP 等协议地址。
- 可以在一次命令中指定多个 URL。
- URL 也可以直接作为位置参数传入。

---

## -H A/ --header

**功能：** 添加或修改 HTTP 请求头。

**基本语法：**
```bash
curl -H "Header: Value" URL
```

**说明：**
- 可以多次使用该参数添加多个请求头。
- 请求头名称与值之间使用冒号分隔。
- 常见请求头包括 `Content-Type`、`Authorization`、`Accept`。

---

## -d / --data

**功能：** 发送 HTTP POST 请求数据。

**基本语法：**
```bash
curl -d "name=tom&age=18" URL
```

**说明：**
- 默认使用 POST 请求。
- 默认按照 `application/x-www-form-urlencoded` 方式处理。
- 可以多次使用该参数追加数据。
- 使用 `@filename` 可以从文件读取数据。

---

## --data-raw

**功能：** 发送原始 HTTP 请求数据。

**基本语法：**
```bash
curl --data-raw "@example" URL
```

**说明：**
- 与 `--data` 类似。
- 不会将数据开头的 `@` 解释为文件读取指令。
- 默认使用 POST 请求。

---

## --data-binary

**功能：** 以二进制形式发送 HTTP 请求数据。

**基本语法：**
```bash
curl --data-binary @data.bin URL
```

**说明：**
- 保留数据中的换行符和其他内容。
- 适合发送文件或需要保持原始格式的数据。
- 默认使用 POST 请求。

---

## --json

**功能：** 以 JSON 格式发送 HTTP 请求数据。

**基本语法：**
```bash
curl --json '{"name":"tom","age":18}' URL
```

**说明：**
- 自动设置 `Content-Type: application/json`。
- 自动设置 `Accept: application/json`。
- 不会自动检查 JSON 数据是否合法。

---

## -o / --output

**功能：** 将响应内容保存到指定文件。

**基本语法：**
```bash
curl -o output.txt URL
```

**说明：**
- 指定下载文件的名称和路径。
- 如果文件已存在，默认覆盖。
- 可以与 `-L` 配合处理重定向。

---

## -O / --remote-name

**功能：** 使用远程文件名保存下载内容。

**基本语法：**
```bash
curl -O URL
```

**说明：**
- 从 URL 中提取文件名。
- 不需要手动指定本地文件名。
- 默认保存到当前工作目录。

---

## -L / --location

**功能：** 自动跟随 HTTP 重定向。

**基本语法：**
```bash
curl -L URL
```

**说明：**
- 当服务器返回重定向响应时自动访问新的 URL。
- 默认情况下 curl 不会自动跟随重定向。
- 可以通过 `--max-redirs` 限制最大重定向次数。

---

## -I / --head

**功能：** 仅获取 HTTP 响应头。

**基本语法：**
```bash
curl -I URL
```

**说明：**
- 使用 HTTP HEAD 请求。
- 不下载响应正文。
- 常用于查看服务器状态、响应头和资源信息。

---

## -v / --verbose

**功能：** 输出详细的通信过程信息。

**基本语法：**
```bash
curl -v URL
```

**说明：**
- 显示请求头和响应头。
- 显示连接建立过程。
- 常用于调试 HTTP、HTTPS 和代理连接。
- 注意输出可能包含认证信息等敏感内容。

---

## -s / --silent

**功能：** 静默执行 curl。

**基本语法：**
```bash
curl -s URL
```

**说明：**
- 不显示进度条和错误信息。
- 不影响响应内容输出。
- 常用于脚本执行。

---

## -S / --show-error

**功能：** 在静默模式下显示错误信息。

**基本语法：**
```bash
curl -sS URL
```

**说明：**
- 通常与 `-s` 配合使用。
- 隐藏进度条，但保留错误信息。
- 适合在 Shell 脚本中使用。

---

## -u / --user

**功能：** 指定服务器认证用户名和密码。

**基本语法：**
```bash
curl -u username:password URL
```

**说明：**
- 支持 HTTP Basic、Digest 等认证方式。
- 如果省略密码，curl 会提示输入。
- HTTPS 可以保护认证信息在传输过程中的安全。

---

## -A / --user-agent

**功能：** 指定 HTTP User-Agent 请求头。

**基本语法：**
```bash
curl -A "Mozilla/5.0" URL
```

**说明：**
- 用于标识客户端类型。
- 可以模拟浏览器或其他客户端的 User-Agent。
- 等价于设置 `User-Agent` 请求头。

---

## -e / --referer

**功能：** 设置 HTTP Referer 请求头。

**基本语法：**
```bash
curl -e "https://example.com" URL
```

**说明：**
- 指定当前请求来源页面。
- 常用于需要 Referer 验证的请求。
- 等价于设置 `Referer` 请求头。

---

## -b / --cookie

**功能：** 发送 HTTP Cookie。

**基本语法：**
```bash
curl -b "session=123456" URL
```

**说明：**
- 可以直接指定 Cookie 字符串。
- 可以通过 `@filename` 从文件读取 Cookie。
- 常用于需要登录状态的 HTTP 请求。

---

## -c / --cookie-jar

**功能：** 将服务器返回的 Cookie 保存到文件。

**基本语法：**
```bash
curl -c cookies.txt URL
```

**说明：**
- 保存服务器通过 Set-Cookie 返回的 Cookie。
- 可以配合 `-b` 实现 Cookie 的读取和保存。
- 常用于维持会话状态。

---

## -x / --proxy

**功能：** 指定代理服务器。

**基本语法：**
```bash
curl -x PROXY URL
```

**说明：**
- 支持 HTTP、HTTPS、SOCKS4、SOCKS5 等代理类型。
- SOCKS5 示例：`socks5h://127.0.0.1:7897`。
- `socks5h` 会将域名解析交给代理服务器。
- 可以使用 `-x ""` 禁用代理。

---

## --connect-timeout

**功能：** 设置连接建立阶段的超时时间。

**基本语法：**
```bash
curl --connect-timeout SECONDS URL
```

**说明：**
- 限制 DNS 解析、TCP 连接及 TLS 握手等连接阶段的耗时。
- 单位为秒，可以使用小数。
- 超时后连接失败。

---

## --max-time

**功能：** 设置整个请求的最大执行时间。

**基本语法：**
```bash
curl --max-time SECONDS URL
```

**说明：**
- 限制整个传输过程的总耗时。
- 包括连接建立和数据传输。
- 超时后 curl 终止请求。

---

## --retry

**功能：** 设置请求失败后的自动重试次数。

**基本语法：**
```bash
curl --retry NUM URL
```

**说明：**
- 指定失败后最多重试的次数。
- 主要针对超时、连接错误以及符合条件的 HTTP 错误。
- 不保证所有类型的失败都会触发重试。

---

## --retry-delay

**功能：** 设置自动重试之间的等待时间。

**基本语法：**
```bash
curl --retry NUM --retry-delay SECONDS URL
```

**说明：**
- 单位为秒。
- 指定每次重试之前的等待时间。
- 可以与 `--retry` 配合使用。

---

## -k / --insecure

**功能：** 跳过 HTTPS 证书验证。

**基本语法：**
```bash
curl -k URL
```

**说明：**
- 不验证服务器证书的有效性。
- 可用于测试环境或自签名证书环境。
- 会降低 HTTPS 连接的安全性，不建议在生产环境使用。

---

## -f / --fail

**功能：** HTTP 请求遇到错误状态码时返回失败。

**基本语法：**
```bash
curl -f URL
```

**说明：**
- HTTP 状态码为 400 或更高时返回错误。
- 不输出对应的 HTTP 错误响应正文。
- 常用于 Shell 脚本判断请求是否成功。

---

## -F / --form

**功能：** 以 multipart/form-data 格式提交表单。

**基本语法：**
```bash
curl -F "name=tom" -F "file=@image.png" URL
```

**说明：**
- 用于模拟 HTML 文件上传表单。
- 支持普通字段和文件字段。
- curl 自动生成 multipart boundary。

---

## -T / --upload-file

**功能：** 上传本地文件到远程服务器。

**基本语法：**
```bash
curl -T file.txt URL
```

**说明：**
- 从本地文件读取数据并上传。
- 常用于 FTP、SFTP 等支持文件上传的协议。
- 对 HTTP 服务器通常使用 PUT 请求。

---

## -G / --get

**功能：** 将数据参数追加到 URL 查询字符串中。

**基本语法：**
```bash
curl -G -d "name=tom&age=18" URL
```

**说明：**
- 将 `-d` 或 `--data` 提供的数据转换为 URL 查询参数。
- 使用 GET 方法发送请求。
- 常用于构造带查询参数的 API 请求。

---

## -C / --continue-at

**功能：** 从指定位置继续传输文件。

**基本语法：**
```bash
curl -C - -O URL
```

**说明：**
- `-C -` 表示自动检测本地文件大小并从断点继续下载。
- 可以指定具体的字节偏移量。
- 需要服务器支持对应的断点续传机制。

---

## --compressed

**功能：** 请求服务器返回压缩内容，并自动解压响应数据。

**基本语法：**
```bash
curl --compressed URL
```

**说明：**
- 自动声明支持的压缩算法。
- 支持的算法取决于 curl 的构建配置。
- 收到压缩响应后自动解压。

---

## --http1.1

**功能：** 强制使用 HTTP/1.1 协议。

**基本语法：**
```bash
curl --http1.1 URL
```

**说明：**
- 使用 HTTP/1.1 建立 HTTP 通信。
- 常用于协议兼容性测试。
- 不自动协商使用 HTTP/2 或 HTTP/3。

---

## --http2

**功能：** 尝试使用 HTTP/2 协议。

**基本语法：**
```bash
curl --http2 URL
```

**说明：**
- 使用 HTTP/2 进行通信。
- HTTPS 通常通过 ALPN 协商协议。
- 需要 curl 构建时启用了 HTTP/2 支持。

---

## --http3

**功能：** 使用 HTTP/3 协议进行通信。

**基本语法：**
```bash
curl --http3 URL
```

**说明：**
- HTTP/3 基于 QUIC 协议，运行于 UDP 之上。
- 需要服务器支持 HTTP/3。
- 需要 curl 构建时启用了 HTTP/3 支持。

---

## --cacert

**功能：** 指定用于验证服务器证书的 CA 证书文件。

**基本语法：**
```bash
curl --cacert ca.pem URL
```

**说明：**
- 使用指定的 CA 证书验证服务器证书。
- 常用于私有 CA 或自定义证书环境。
- 不会关闭证书验证。

---

## --cert

**功能：** 指定客户端证书。

**基本语法：**
```bash
curl --cert client.pem URL
```

**说明：**
- 用于 HTTPS 双向 TLS 认证。
- 需要服务器要求或支持客户端证书认证。
- 可以根据证书格式指定相应参数。

---

## --key

**功能：** 指定客户端证书对应的私钥文件。

**基本语法：**
```bash
curl --cert client.pem --key client.key URL
```

**说明：**
- 通常与 `--cert` 配合使用。
- 用于客户端 TLS 身份验证。
- 私钥文件应妥善保管，避免泄露。

---

## --interface

**功能：** 指定网络接口或本地 IP 地址进行连接。

**基本语法：**
```bash
curl --interface INTERFACE URL
```

**说明：**
- 可以指定网络接口名称。
- 也可以指定本地 IP 地址。
- 常用于多网卡环境下控制网络出口。

---

## --ipv4

**功能：** 强制使用 IPv4 地址进行连接。

**基本语法：**
```bash
curl --ipv4 URL
```

**说明：**
- 只使用 IPv4 地址。
- 不使用 IPv6 地址进行连接。
- 常用于排查 IPv6 网络连接问题。

---

## --ipv6

**功能：** 强制使用 IPv6 地址进行连接。

**基本语法：**
```bash
curl --ipv6 URL
```

**说明：**
- 只使用 IPv6 地址。
- 不使用 IPv4 地址进行连接。
- 需要本地网络和目标服务器支持 IPv6。

---

## --help

**功能：** 显示 curl 帮助信息。

**基本语法：**
```bash
curl --help
```

**说明：**
- 显示常用命令参数。
- 可以使用 `curl --help all` 查看更多参数。
- 可以通过 `curl --help category` 查看指定类别的参数。

---

## --version

**功能：** 显示 curl 版本及构建信息。

**基本语法：**
```bash
curl --version
```

**说明：**
- 显示 curl 版本号。
- 显示支持的协议。
- 显示构建时启用的 TLS、压缩和 HTTP 协议相关功能。
