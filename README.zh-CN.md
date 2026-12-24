# Reddit 帖子搜索 API 与社区讨论分析

[English](README.en.md) · [OneFeedAPI](README.md)

两个帖子分别属于 Coffee 和 coffee，统一大小写后归入同一社区。样例的评论数中位数为 5。报告里列出有评论数的帖子数，避免误把样本规模当成社区活跃人数。

## 示例与结果核对

在仓库根目录运行。
```sh
python3 report.py
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "a",
  "ext": {
    "subreddit": "Coffee"
  },
  "metrics": {
    "comments": 2
  }
}
```
脚本计算结果节选
```json
{
  "community": "coffee",
  "posts": 2,
  "reported": 2,
  "median_comments": 5.0
}
```

## 相关接口与参数

- [Reddit 帖子搜索](https://onefeedapi.com/zh/apis/reddit/posts/search/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=guide_zh&capability=reddit.posts.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=guide_zh)
