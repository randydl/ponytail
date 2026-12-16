---
name: DeepSeek Search
description: 使用 DeepSeek 官方搜索 API 搜索互联网，获取最新信息、技术资料和网页内容。
---

# DeepSeek 网页搜索

先测试直连，不通时再逐个测试以下代理，选用可连通者（返回 401 即代表连通）：

- `http://127.0.0.1:13128`
- `http://172.19.92.23:13128`
- `http://172.19.92.25:13128`

```bash
# 直连
curl -m 5 https://api.deepseek.com/models
# 代理
curl -x <代理> -m 5 https://api.deepseek.com/models
```

直连不可用时，为后续 curl 命令加上 `-x <选定的代理>`。

## 密钥

API key 存放在 `~/.env` 文件中。shell 每条命令独立运行，因此 `source` 必须与 curl 写在同一条命令里：

```bash
set -a && source ~/.env && set +a && curl ...
```

不要把密钥明文写进命令或回复。

## 搜索

```bash
curl -s https://api.deepseek.com/v1/tools/search \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "<搜索词>", "ori_question": "<用户的原始提问>", "count": 10, "need_content": true}'
```

返回 `results` 数组，每条结果含 `title`、`url`、`summary`、`content`、`date`，以及两个质量信号：

- `rerank_score`：相关性评分 0–3，≥ 1.5 为高质量结果。
- `authority`：权威等级 0–4，≥ 3 为高权威来源。

## 抓取

当搜索结果摘要不足以支持深入分析时，可以使用 Fetch API 获取特定网页正文。

```bash
curl -s https://api.deepseek.com/v1/tools/fetch \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "<网址>"}'
```

## 规则

- **克制搜索** 按成功请求计费（$0.75 / 1000 次），未命中时改写关键词重试即可。
- **善用运算符** `site:`、`-site:`、`lang:zh,en`、`after:2025`、`before:2025`。
- **看错误码行事** 408 / 429 / 5xx 请稍候重试；402 请用户充值；404 换链接，请不要再重试。
- **优先高质量结果** 依 `rerank_score` 与 `authority` 挑选，回复中列出标题、链接与摘要，观点注明出处。
