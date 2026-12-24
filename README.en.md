# Search Reddit posts and compare subreddit discussions

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Coffee and coffee collapse to one subreddit. The two example posts have a median of five comments. Keep the count of posts with a reported metric alongside it, since post counts cannot tell you how many people participated.

## Try the example and check the result

Run from the repository root.
```sh
python3 report.py
```
First record from the [input fixture](sample.json).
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
Computed report excerpt
```json
{
  "community": "coffee",
  "posts": 2,
  "reported": 2,
  "median_comments": 5.0
}
```

## Endpoint reference

- [Reddit post search](https://onefeedapi.com/apis/reddit/posts/search/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=guide_en&capability=reddit.posts.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=reddit-api&utm_content=guide_en)
