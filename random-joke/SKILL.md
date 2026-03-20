---
name: random-joke
description: 随机笑话 - 每天整活必备开心果
metadata: {"clawdbot":{"emoji":"😂","requires":{"bins":["curl"]}}}
---

# 随机笑话

获取随机中文笑话、段子、神回复。

## 免费 API

### 笑话集 (推荐)

```bash
# 随机笑话
curl -s "https://api.juheapi.com/japi/toh?key=YOUR_KEY&v=1.0&type=33"

# 分类笑话
curl -s "https://api.juheapi.com/japi/toh?key=YOUR_KEY&v=1.0&type=29"  # 文字笑话
```

### 段子网

```bash
curl -s "https://api.pengfu.cn/xiaohua/text/page/1"
```

### 摸鱼论坛 (JSON)

```bash
curl -s "https://api.oick.cn/dutiyu/api.php?type=json"
```

## 本地随机笑话 (无需网络)

```bash
# 预设笑话列表
jokes=(
  "有一天，一个程序员去世了，他的墓碑上写着：'这里睡着的是一个while(true)的人。'"
  "为什么程序员总是弄混圣诞节和万圣节？因为 Oct 31 = Dec 25。"
  "程序员的四大谎言：1. 我马上改完 2. 这个bug很简单 3. 我测试过了 4. 这不是我写的"
  "PHP是最好的语言.jpg"
  "前端三种人：一种是写DIV的，一种是写DIV的同时写BUG的，还有一种是DIV都不写的。"
)

# 随机输出
echo "${jokes[$((RANDOM % ${#jokes[@]}))]}"
```

## 使用建议

- 免费 API 可能有频率限制，建议添加缓存
- 可以定时更新笑话库
- 配合 cron 实现每日自动发送笑话

## 注意事项

- 笑话内容需适当筛选，避免敏感内容
- 部分 API 需要申请 API Key
