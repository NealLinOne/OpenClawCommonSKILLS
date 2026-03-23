---
name: today-in-history
description: 历史上的今天 - 每天一条历史冷知识
metadata: {"clawdbot":{"emoji":"📜","requires":{"bins":["curl"]}}}
---

# 历史上的今天

获取历史上今天发生的事件。

## 使用方法

```bash
# 获取历史上的今天事件
curl -s "https://history.muffinlabs.com/date"
```

返回 JSON 格式，包含：
- `date`: 日期
- `Events`: 历史事件数组
- `Births`: 出生名人
- `Deaths`: 去世名人

## 示例输出

```json
{
  "date": "3月20日",
  "Events": [
    {
      "year": "1996年",
      "text": "中国科学家首次确认发现艾滋病病毒"
    }
  ]
}
```

## 中文数据源 (推荐)

```bash
# 使用中文 API
curl -s "https://api.juheapi.com/japi/toh?key=YOUR_KEY&date=$(date +%m%%2F%d)"
```

或者使用固定日期查询：
```bash
curl -s "https://api.juheapi.com/japi/toh?key=YOUR_KEY&date=3%2F20"
```

## 注意事项

- 免费 API 有调用次数限制
- 建议缓存结果避免重复请求
- 部分历史事件可能存在争议
