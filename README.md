# HotDownloader UFI payload (ARM64 / aarch64)

本仓库仅用于存放 [lerdb/HotDownloader](https://github.com/lerdb/HotDownloader) 服务端与网页前端的 **aarch64 静态构建产物**，供 UFI 随身 WiFi（中兴 F50，展锐 T760 / ARMv8）上的 `UFI_HotDownloader_arm64.js` 安装插件联网下载。

- 上游项目：https://github.com/lerdb/HotDownloader （Apache-2.0）
- 构建配置：`cargo zigbuild --release --locked --target aarch64-unknown-linux-musl`，`CARGO_PROFILE_RELEASE_OPT_LEVEL=z`、LTO、`panic=abort`、strip
- `hotdownloader-aarch64.xz`：服务端静态二进制（xz -9e 压缩）
- `web.tar.xz`：网页前端构建产物（xz -9e 压缩的 tar 包）
- `unxz-aarch64`：xz-embedded 的 `xzminidec` 静态解码器（供校验/备用）

校验值见 `SHA256SUMS` 与 Releases 附件。本项目未修改 HotDownloader 源码，仅分发构建产物，许可证见 `LICENSE`（Apache License 2.0）。
