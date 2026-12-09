# 每日资讯数据

Smith 的「每日资讯」数据仓库：每天早上 8 点（北京时间）更新一期，汇总最近一周的 AI 新闻、热门 GitHub 项目和新发布的 LSPosed 模块。供资讯 App 与资讯页拉取，任何网络均可查看。

## 数据格式

### `index.json`

期数索引，数组，最新一期在最前：

```json
[
  {
    "date": "2026-12-08",
    "title": "每日汇总（2026-12-01—2026-12-08）",
    "counts": { "ai": 7, "github": 5, "lsposed": 5 }
  }
]
```

- `date`：期数日期，`YYYY-MM-DD`
- `title`：该期标题（含覆盖的日期范围）
- `counts`：三个板块各自的条目数量

### `issues/<date>.json`

单期全文，文件名即期数日期，如 `issues/2026-12-08.json`：

```json
{
  "date": "2026-12-08",
  "title": "每日汇总（2026-12-01—2026-12-08）",
  "sections": {
    "ai": {
      "conclusion": "本板块一句结论",
      "items": [
        {
          "title": "条目标题",
          "summary": "一句话说明",
          "url": "https://example.com/source",
          "link_text": "来源标题"
        }
      ]
    },
    "github": { "conclusion": "...", "items": [] },
    "lsposed": { "conclusion": "...", "items": [] }
  }
}
```

三个板块固定为 `ai`（AI 新闻）、`github`（热门 GitHub 项目）、`lsposed`（新发布的 LSPosed 模块）。

## 拉取地址

jsDelivr（国内访问较快，有缓存，拉取时可加时间戳参数绕过）：

- 索引：https://cdn.jsdelivr.net/gh/EzraJay2333/daily-news@main/index.json
- 单期：https://cdn.jsdelivr.net/gh/EzraJay2333/daily-news@main/issues/2026-12-08.json

GitHub raw（实时，无 CDN 缓存）：

- 索引：https://raw.githubusercontent.com/EzraJay2333/daily-news/main/index.json
- 单期：https://raw.githubusercontent.com/EzraJay2333/daily-news/main/issues/2026-12-08.json

数据由奶蛙每天 8 点自动推送更新。
