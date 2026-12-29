# Heaven Updates

本仓库仅作为 **Heaven Android 客户端** 的加密更新源仓库，**不包含任何项目源代码**。

- `manifest/stable.json`：正式版更新清单
- `manifest/beta.json`：测试版更新清单
- GitHub Releases：存放经本地 **AES-256-GCM** 加密后的 `.hpk` 安装包（客户端下载后本地流式解密并校验 SHA-256 后拉起安装）

## 版本号命名规范

- **测试版（Beta）**：`be-0.0x.a`（`x` 为大版本号，`a` 为 `versionCode`；如 v1 第 1 版为 `be-0.01.1`，第 2 版为 `be-0.01.2`）
- **正式发行版（Release）**：`re-0.0x.c`（`x` 为大版本号，`c` 为小版本号；如 v1 正式版为 `re-0.01.0`、`re-0.01.1`）
