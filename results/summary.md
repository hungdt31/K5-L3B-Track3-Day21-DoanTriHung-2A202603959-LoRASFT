# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.15 | 1.00 | 946 | 8776 | live |
| base-tool-few | tool | few | 0.38 | 0.35 | 1.00 | 1917 | 10407 | live |
| base-sql-few | sql | few | 0.27 | 0.15 | 0.63 | 471 | 1894 | live |
| adapted-tool-zero | tool | zero | 0.97 | 0.90 | 1.00 | 1035 | 3111 | live |
| adapted-sql-few | sql | few | 0.38 | 0.35 | 1.00 | 471 | 1335 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.9
 },
 "tokens_per_solved": {
  "base_best": 10407,
  "adapted": 3111
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.35,
  "delta": 0.2
 }
}
```
