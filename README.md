# Reddit 帖子搜索 API 与社区讨论分析 · Search Reddit posts and compare subreddit discussions

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=readme_zh&capability=reddit.posts.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=readme_en&capability=reddit.posts.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=readme_en)

Compare post counts and median replies by subreddit. 分社区计算样本数与评论数中位数。未返回 ext.subreddit 时单列为 unknown，评论数缺失不计入中位数。

[中文接口说明](https://onefeedapi.com/zh/apis/reddit/posts/search/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api) · [API reference](https://onefeedapi.com/apis/reddit/posts/search/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api)

## 本地运行 · Offline demo

Python 3.9+ · No key or installation required. All demo records are synthetic.

```sh
python3 report.py
python3 -m unittest
```

<details><summary>示例输出 · Sample output</summary>

```json
{
  "source": "demo",
  "items_received": 2,
  "report": [
    {
      "community": "coffee",
      "posts": 2,
      "reported": 2,
      "median_comments": 5.0
    }
  ],
  "has_more": false,
  "billing": null
}
```
</details>

Use `python3 report.py --input private/page.json` to analyze a saved OneFeedAPI page locally. Keep customer data outside version control. Missing values remain unknown.

## 实时查询 · One paid page

`GET /v1/reddit/posts/search` · `reddit.posts.search`

```json
{
  "query": "coffee grinder"
}
```

Install the [Python SDK](https://github.com/onefeedapi/onefeedapi-python) and set ONEFEED_API_KEY in your local secret manager. Check [current pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api) first. Replace the example input with a public search term.

```sh
python3 -m pip install onefeedapi==0.1.0
python3 report.py --live "coffee grinder" --max-price 0.002
```

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。失败请求不扣费，成功返回空列表可能计费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Successful empty pages may use credits. Failed requests are free. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[Reddit 社区讨论比较](https://onefeedapi.com/zh/apis/reddit/posts/search/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=field_note)**

把回复数中位数和样本条数放在一起。只有一篇帖子的社区，其“中位数”就是这一篇的回复数。

Include sample sizes so one viral post does not stand in for an entire subreddit.
