# Loon-config

个人 Loon 主配置与自维护插件（远端分发）。

| 文件 | 说明 |
|---|---|
| `main.lcf` | 脱敏主配置（订阅 token 与 CA 私钥以占位符替换，导入时保留本机订阅/证书） |
| `Plugins/Meituan_remove_ads.lpx` | 美团去广告插件，迁移自 ZenmoFeiShi/Qx 的 MT.snippet（2026-10-25） |
| `Scripts/Meituan_remove_ads.js` | 美团去广告响应脚本，适配自 ZenmoFeiShi/Qx 的 MT.js |

真实主配置（含 CA 私钥与订阅 token）不入库，仅同步脱敏版 `main.lcf`。
