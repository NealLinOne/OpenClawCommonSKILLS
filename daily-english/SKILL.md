---
name: daily-english
description: 每日英语 - 每天一句英语名言
metadata: {"clawdbot":{"emoji":"📝","requires":{"bins":["curl"]}}}
---

# 每日英语

每天一条英语名言警句，学习英语的同时汲取智慧。

## 免费 API

### 一言 API

```bash
# 每日英文名言
curl -s "https://v1.hitokoto.cn/?c=i&encode=json"
```

返回格式：
```json
{
  "hitokoto": "The only way to do great work is to love what you do.",
  "from": "Steve Jobs"
}
```

## 本地名言库

```bash
quotes=(
  "The only way to do great work is to love what you do. - Steve Jobs"
  "Stay hungry, stay foolish. - Steve Jobs"
  "Think different. - Apple"
  "Code is like humor. When you have to explain it, it's bad. - Cory House"
  "First, solve the problem. Then, write the code. - John Johnson"
  "Simplicity is the ultimate sophistication. - Leonardo da Vinci"
)

echo "${quotes[$((RANDOM % ${#quotes[@]}))]}"
```

## 常用英文格言

- "The only way to do great work is to love what you do."
- "Stay hungry, stay foolish."
- "Think different."
- "Code is like humor. When you have to explain it, it's bad."
- "Simplicity is the ultimate sophistication."

## 注意事项

- 一言 API 免费且无需 Key
- 部分名言可能没有作者信息
