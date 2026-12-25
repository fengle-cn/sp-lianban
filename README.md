# sp-lianban — 《枫叶·联办》远程清单

本仓库只存放《枫叶·联办》插件（SPMod 独立插件，mod id `sp_lianban`）的**远程联办清单**，不含插件代码。

- `bans.json`：联办清单（签名原文）
- `bans.json.sig`：发布者 RSA-2048 私钥对 `bans.json` 的签名（Base64）

## 清单头部字段

| 字段 | 说明 |
|---|---|
| `appeal_qq_group` | 申诉 QQ 群号 |
| `appeal_text` | 申诉说明 |
| `report_form_url` | 共享飞书上报表单（公开） |
| `public_list_url` | 联办公示名单（全部审核状态、已脱敏、同 SteamID 重复提交只显示主记录） |

- 上报表单：https://my.feishu.cn/share/base/shrc6qZYdyNW6ibeLBa5Ts3Olde
- 公示名单（公开、已脱敏）：https://my.feishu.cn/share/base/dashboard/shrc6mkHZckFIreVpo3Pm7llITc

## 插件默认拉取地址

1. `https://raw.githubusercontent.com/fengle-cn/sp-lianban/main/bans.json`
2. `https://gh-proxy.com/https://raw.githubusercontent.com/fengle-cn/sp-lianban/main/bans.json`
3. `https://cdn.jsdelivr.net/gh/fengle-cn/sp-lianban@main/bans.json`（以及 fastly.jsdelivr 镜像）

签名文件与清单同源同目录（`bans.json.sig`），插件验签通过才会采用，验签失败自动回退本地缓存。

## 更新流程（仅持有私钥的负责人）

1. 在飞书「枫叶联办·上报与审核」后台核对已核实条目；
2. 编辑本地 `bans_source.json` 的 `entries`；
3. 运行 `python build/sign_bans.py build/bans_source.json build/out` 重签；
4. 用新生成的 `bans.json` 与 `bans.json.sig` 覆盖本仓库同名文件提交即可（房主端 10 分钟内同步）。

私钥只保存在负责人本机，绝不提交到本仓库。

申诉 QQ 群：1139109434
