# x_sentiment_trader

A StarkBot agent skill that measures social sentiment on X (Twitter) for a crypto token or NFT collection and maps the score to buy / sell / hold decisions using configurable thresholds.

The repository contains two parts:

- **Skill definition** (`skills/x_sentiment_trader/x_sentiment_trader.md`) — the agent workflow: fetch recent posts, score sentiment, avoid over-trading via memory, and execute swaps through StarkBot tools.
- **Sentiment script** (`skills/x_sentiment_trader/ skills/x_sentiment_trader/scripts/sentiment.py`) — a dependency-free Python script that scores text.

## How the sentiment script works

`sentiment.py` reads aggregated post text from stdin and counts positive words (`buy`, `moon`, `bullish`, `pump`, ...) against negative words (`sell`, `bearish`, `scam`, `dump`, `rug`, ...). The score is `(positive - negative) / total_words`, clamped to the range `-1` (very negative) to `1` (very positive), and printed as JSON:

```json
{"score": 0.5714285714285714}
```

Empty input returns a neutral `0.0` score.

## Run the script

Requires Python 3 only — no external packages.

```bash
echo "bullish pump, great buy opportunity, moon soon" \
  | python3 "skills/x_sentiment_trader/ skills/x_sentiment_trader/scripts/sentiment.py"
```

## Skill arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `token` | yes | — | Token symbol or NFT collection name (e.g. `ETH`, `BTC`) |
| `threshold_buy` | no | `0.5` | Sentiment score that triggers a buy |
| `threshold_sell` | no | `-0.5` | Sentiment score that triggers a sell |
| `amount` | no | `0.1` | Trade amount in ETH |

The skill requires a `TWITTER_API_KEY` for fetching posts and uses StarkBot tools (`twitter_read`, `swap_execute`, `memory_store`, `memory_get`) for data and execution.

## Tech

- Python 3, standard library only (sentiment script)
- StarkBot skill format (Markdown frontmatter + agent instructions)

## Limitations

This is an experimental hackathon-style skill. The sentiment model is a simple keyword counter, not a trained NLP model, and trading depends on StarkBot tools and a funded wallet. Nothing here is financial advice.
