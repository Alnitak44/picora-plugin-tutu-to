# tutu.to × Picora 合并插件（authModes）实测记录

v2.0.0 实测：2026-12-04
环境：测试虚拟机（box Linux）+ curl（经代理）
工具链：官方 [Picora-Plugin-Maker.skill](https://github.com/Alnitak44/Picora-Plugin-Maker.skill) 的 `scripts/picora_plugin.py`
测试图：4×4 PNG（73 B）

## 背景与修正

v1.0.0 曾把 tutu.to 拆成 `api-v2/` 与 `guest/` 两个插件，理由是「一个 `upload` 块无法按配置切换响应路径」。这个结论是错的：Picora **1.1.0** 增加了 `authModes` 能力，见 [更新日志](https://github.com/Alnitak44/Picora/blob/main/Version_update_log.md) 与 [多登录方式文档](https://github.com/Alnitak44/picora-plugins/blob/main/docs/PLUGINS.md)。

客户端源码 `lib/app/plugins/uploader_registry.dart` 中：
```dart
final mode = manifest.authMode(scoped['authMode']?.toString());
final uploadSpec = mode?.upload ?? manifest.upload;
final prepareSpec = [...manifest.prepare, ...?mode?.prepare];
```
即按所选模式切换整套上传请求与响应解析。本插件据此合并为一个包。

## 插件结构

| 层级 | 内容 |
| --- | --- |
| 根 `config` | `baseUrl`（两种模式共用） |
| `authModes[0] guest` | `expirationDays`（7/30），`POST /api/v3/uploads`，响应 `ok / img_url / th_url` |
| `authModes[1] api-key` | `apiKey`（secret，必填），`POST /api/2/upload`，`Authorization: Bearer`，响应 `success.code / image.url` |
| `requires` | `auth-modes`、`response-conditions` |
| `permissions.network` | `config.baseUrl` |

`plugin.json` 版本 2.0.0，ID 沿用 `cn.tutu.picora.tutu-to`，最低客户端 1.1.0。

## 端到端回归（按模式分别渲染后经 curl 发送）

| 模式 | 请求 | 结果 |
| --- | --- | --- |
| `guest` | `POST /api/v3/uploads`，`source` + `client_upload_id` + `visibility` + `expiration_days` | ✅ HTTP 200，10.3s，`ok:true`，返回 `img_url` |
| `guest` 直链回访 | `https://t.tutu.to/img/T2qQ` | ✅ HTTP 200，73 B，与原图逐字节一致 |
| `api-key`（无效 Key） | `POST /api/2/upload`，`Authorization: Bearer PROBE-KEY-NOT-VALID` | ✅ HTTP 400，`{"error":{"code":230,"message":"Invalid API v2 key."}}`，与声明的错误路径一致 |

> 注：回放工具的 `--send` 在本机直连不走代理，故用工具渲染出请求后由 curl 发送；官方新版工具的 `replay --auth-mode` dry-run 已验证两种模式的 URL、请求头与字段切换正确。

## 工具链验证

| 步骤 | 结果 |
| --- | --- |
| 官方 `validate plugin/` | 预检通过（仅有投稿链接白名单警告，自用安装不受影响） |
| 官方 `validate --zip` | 预检通过 |
| 官方 `replay --auth-mode guest` | 渲染出 `/api/v3/uploads` + 游客字段 ✅ |
| 官方 `replay --auth-mode api-key` | 渲染出 `/api/2/upload` + Bearer 头 ✅ |
| 官方 `pack` | 5508 B、5 条目、根目录无嵌套 |
| SHA256 | `60df8e93d52b9e446b2b477e14b1142cc842f2aaddd5c70bc029245ff204680e` |

## 已知限制

- **API Key 模式成功响应未经实测**：官方文档示例的 `image` 对象没有 `url` 字段，插件声明的 `image.url` 依据文档正文；需要真实 Key 才能确认。若上传成功却提示「未找到图片链接」，即为此处需修正。
- **游客通道非官方**：`/api/v3/uploads` 是网页内部接口，文档未收录，站方调整即可使其失效；触发验证码时插件无法处理。
- **未做云端删除**：游客上传本身不可删除，API v2 文档未提供删除接口。
- **未做匿名上传开关**：`anonymousUpload` 只隐藏公开上传者身份、仍需 Key，与游客模式无关。
- **需 Picora 1.1.0+**：旧版客户端的 `requires` 白名单不含 `auth-modes`，会拒绝安装。
- **客户端未覆盖**：本地 ZIP 安装、模式下拉与表单切换未实测，客户端解析为最终标准。

## 探测证据与测试残留

`probe/`（仅测试虚拟机）：`guest_e2e_response.json`、`apiv2_invalid_key_response.json`、`config_guest.json`、`config_apikey.json`、`guest_no_file_response.json`、`guest_wrong_origin_response.json`。

任务期间在 tutu.to 留下的 4×4 测试图（游客模式，7 天后自动过期，无法主动删除）：
`Xk2Y`、`LD2R`、`eXSg`、`eXlE`、`7g4G`、`c6mK`、`T2qQ`。
