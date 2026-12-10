# 每日资讯数据（Schema v2）

Ezra 的「每日资讯」数据仓库：每天早上 8 点（北京时间）更新一期，覆盖 AI 工程与前沿、GitHub 开源雷达、玩机与 LSPosed、极客视野与安全四个频道。供资讯 App 拉取，任何网络均可查看。

2026-12-10 起全面切换 Schema v2（旧格式 `index.json` + `issues/` 已停更，仓库中保留不动，不再更新）。

## 仓库结构

```text
├── data/
│   ├── manifest.json          # 轻量清单（App 启动时优先请求，对比 latest_date / content_hash 决定是否拉新数据）
│   ├── latest.json            # 最新一期完整资讯（镜像，快速拉取）
│   └── archive/
│       ├── 2026-12-09.json    # 历史按日归档
│       └── 2026-12-10.json
└── config/
    └── watched_repos.json     # Ezra 已 Star / 重点监控的仓库清单（大版本雷达扫描用）
```

## 数据格式

### `data/manifest.json`

```json
{
  "schema_version": "2.0",
  "latest_date": "2026-12-10",
  "updated_at": "2026-12-10T08:00:00+08:00",
  "content_hash": "sha256:<latest.json 内容的 sha256>",
  "available_dates": ["2026-12-10", "2026-12-09"],
  "stats": { "total_items": 18, "by_channel": { "ai": 6, "github": 5, "android_mod": 4, "geek": 3 } }
}
```

### `data/latest.json` / `data/archive/<date>.json`

```json
{
  "schema_version": "2.0",
  "date": "2026-12-10",
  "generated_at": "2026-12-10T08:00:00+08:00",
  "bento_summary": {
    "hero_item_id": "20261210-ai-01",
    "github_rising_item_id": "20261210-gh-01",
    "android_mod_new_count": 4,
    "daily_tagline": "一句话概括今日看点"
  },
  "items": [
    {
      "id": "20261210-mod-01",
      "channel": "android_mod",
      "is_hero": false,
      "title": "条目标题",
      "source_name": "GitHub Releases",
      "source_url": "https://github.com/owner/repo",
      "published_at": "2026-12-10T08:00:00+08:00",
      "cover_image_url": null,
      "accent_color_hint": "#D97706",
      "tags": ["LSPosed", "Android 15+"],
      "reading_time_sec": 65,
      "summary": {
        "tldr": "一句话速览（25–45 字）",
        "key_points": ["核心要点，每条不超过 40 字", "共 3–4 条"],
        "deep_dive": "技术原理 / 详细拆解（150–300 字 Markdown）",
        "counter_perspective": "反方视角 / 避坑提示（可选，无则为 null）"
      },
      "github_meta": {
        "repo_full_name": "owner/repo",
        "stars": 420,
        "stars_delta": null,
        "language": "Kotlin",
        "latest_version": "v1.2.0",
        "is_major_release": false,
        "obtainium_compatible": true,
        "mod_requirements": ["LSPosed", "Android 15+"],
        "release_assets": [
          { "name": "app-release.apk", "download_url": "https://github.com/owner/repo/releases/download/v1.2.0/app-release.apk", "size_bytes": 1843200, "asset_type": "apk" }
        ]
      }
    }
  ]
}
```

约定：

- 频道 `channel` 四个：`ai`（AI 工程与前沿）、`github`（GitHub 开源雷达）、`android_mod`（玩机与 LSPosed）、`geek`（极客视野与安全）。历史归档由旧格式转换而来，只有前三个频道。
- 非 GitHub 类资讯 `github_meta` 为 `null`；拿不到的指标填 `null`/空数组，不编造。
- `cover_image_url` 无清晰横图时为 `null`。
- `release_assets` 只收 `.apk` / `.zip` 可安装资产（排除 debug 包），直链均已验证可访问。

## 拉取地址

jsDelivr（国内访问较快，有缓存，拉取时可加时间戳参数绕过）：

- 清单：https://cdn.jsdelivr.net/gh/EzraJay2333/daily-news@main/data/manifest.json
- 最新一期：https://cdn.jsdelivr.net/gh/EzraJay2333/daily-news@main/data/latest.json
- 历史归档：https://cdn.jsdelivr.net/gh/EzraJay2333/daily-news@main/data/archive/2026-12-10.json

GitHub raw（实时，无 CDN 缓存）：

- 清单：https://raw.githubusercontent.com/EzraJay2333/daily-news/main/data/manifest.json
- 最新一期：https://raw.githubusercontent.com/EzraJay2333/daily-news/main/data/latest.json
- 历史归档：https://raw.githubusercontent.com/EzraJay2333/daily-news/main/data/archive/2026-12-10.json

数据由奶蛙每天 8 点自动推送更新。
