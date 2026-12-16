# tvbox-sub

TVBox / FongMi 影视仓订阅配置与直播源（配合 thevip001/tvbox-agg 每日聚合整理）。

## 点播订阅

| 文件 | 说明 | 地址 |
|---|---|---|
| `tvconfig.json` | 5 个公开苹果 CMS 采集源 + 2 路精选直播（2026-11-14） | https://cdn.jsdelivr.net/gh/efefsdwd/tvbox-sub@main/tvconfig.json |
| `tvconfig-agg.json` | 聚合增强版：原有 5 源 + tvbox-agg 采集站 60 个（共 65 站）+ 直播源 60 路 + 解析 276 条（2026-12-16 合并） | https://cdn.jsdelivr.net/gh/efefsdwd/tvbox-sub@main/tvconfig-agg.json |

## 直播源

| 文件 | 说明 | 地址 |
|---|---|---|
| `live_main.txt` | 精选直播·主流频道 | https://cdn.jsdelivr.net/gh/efefsdwd/tvbox-sub@main/live_main.txt |
| `live_local.txt` | 精选直播·地方频道 | https://cdn.jsdelivr.net/gh/efefsdwd/tvbox-sub@main/live_local.txt |
| `live_agg.txt` | 由 tvbox-agg `live.json` 选 5 路源合并去重：948 个频道、14 个分组（央视/卫视/地方/电影/电视剧/纪录/少儿/春晚/数字台/港澳台/体育/新闻/音乐/其他） | https://cdn.jsdelivr.net/gh/efefsdwd/tvbox-sub@main/live_agg.txt |

Raw 备用地址：

- https://raw.githubusercontent.com/efefsdwd/tvbox-sub/main/live_agg.txt
- https://raw.githubusercontent.com/efefsdwd/tvbox-sub/main/tvconfig-agg.json

说明：采集站与直播源均来自第三方公开地址，可能随时失效；`live_agg.txt` 与 `tvconfig-agg.json` 为 2026-12-16 的静态快照，不会自动更新。
