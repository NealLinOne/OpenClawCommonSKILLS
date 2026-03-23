---
name: currency-converter
description: 汇率转换 - 实时查询各国货币汇率
metadata: {"clawdbot":{"emoji":"💱","requires":{"bins":["curl","jq"]}}}
---

# 汇率转换

实时查询和转换各国货币汇率。

## 免费 API

### 汇率 API (推荐)

```bash
# 免费无需 Key
curl -s "https://api.exchangerate-api.com/v4/latest/CNY"
```

### open.er-api.com (无需 Key)

```bash
curl -s "https://open.er-api.com/v6/latest/CNY"
```

## 基础用法

### 查询汇率

```bash
# 人民币换美元
curl -s "https://api.exchangerate-api.com/v4/latest/CNY" | jq '.rates.USD'

# 人民币换日元
curl -s "https://api.exchangerate-api.com/v4/latest/CNY" | jq '.rates.JPY'
```

### 货币转换

```bash
# 100 人民币换美元
amount=100
rate=$(curl -s "https://api.exchangerate-api.com/v4/latest/CNY" | jq -r '.rates.USD')
result=$(echo "$amount * $rate" | bc)
echo "100 CNY = $result USD"
```

## 常用货币代码

| 代码 | 货币 |
|------|------|
| CNY | 人民币 |
| USD | 美元 |
| EUR | 欧元 |
| GBP | 英镑 |
| JPY | 日元 |
| KRW | 韩元 |
| HKD | 港币 |
| SGD | 新加坡元 |

## 注意事项

- 免费 API 有请求频率限制
- 汇率数据可能有延迟
- 实际交易请以银行实时汇率为准
