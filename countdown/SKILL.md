---
name: countdown
description: 倒数日计算器 - 帮你记住重要的日子
metadata: {"clawdbot":{"emoji":"📅","requires":{"bins":["date"]}}}
---

# 倒数日计算器

计算距离某个重要日期还有多少天。

## 基础用法

### 计算倒数日

```bash
# 计算距离目标日期还有多少天
target="2025-01-01"
days=$(( ($(date -d "$target" +%s) - $(date +%s)) / 86400 ))
echo "距离 $target 还有 $days 天"
```

### 计算纪念日

```bash
# 从某个日期到现在过了多少天
start="2020-01-01"
days=$(( ($(date +%s) - $(date -d "$start" +%s)) / 86400 ))
echo "从 $start 到现在已经 $days 天"
```

## 实用脚本

### 倒数日提醒 (Shell)

```bash
#!/bin/bash

# 设置目标日期 (格式: YYYY-MM-DD)
TARGET_DATE="2025-02-14"

# 计算天数差
target_ts=$(date -d "$TARGET_DATE" +%s 2>/dev/null)
now_ts=$(date +%s)

if [ -z "$target_ts" ]; then
    echo "日期格式错误，请使用 YYYY-MM-DD 格式"
    exit 1
fi

diff_days=$(( (target_ts - now_ts) / 86400 ))

if [ $diff_days -gt 0 ]; then
    echo "📅 距离 $TARGET_DATE 还有 $diff_days 天"
elif [ $diff_days -eq 0 ]; then
    echo "🎉 就是今天！"
else
    echo "📆 $TARGET_DATE 已经过去了 $((-diff_days)) 天"
fi
```

## 注意事项

- 日期格式必须是 `YYYY-MM-DD`
- 时区以服务器时间为准
- 跨年日期需要处理年份边界情况
