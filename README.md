# OpenClaw 每日新闻简报

📰 基于 OpenClaw 的自动化新闻简报系统，支持 RSS 抓取、AI 摘要、质量打分、智能去重。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-3.0-green.svg)
[![NHS Agentic Readiness](https://nothumansearch.ai/badge/xquik.com.svg)](https://nothumansearch.ai/site/xquik.com)

---

## ✨ 功能特性

- 🔄 **自动抓取** - 7+ 新闻源（IT 之家、36 氪、InfoQ、虎嗅等）
- 🤖 **AI 摘要** - 自动生成 1-2 句摘要，不重复标题信息
- 📊 **质量打分** - 来源可信度 + 关键词 + 时效性，隐藏低质新闻
- 🔀 **智能去重** - 标题相似度检测，保留最优源
- ⏰ **定时发送** - 每天 8:00 自动发送 + 漏发补发机制
- 📁 **智能分类** - 6 大分类（头条/AI/科技/财经/宏观/极客）

---

## 🚀 快速开始

### 前置条件

- OpenClaw 已安装并配置
- Chrome 浏览器 + OpenClaw 扩展（用于浏览器自动化）
- 网络连接正常

### 安装步骤

#### 1. 复制配置

将以下文件复制到你的 OpenClaw workspace：

```bash
# 复制配置文件
cp config/news-daily.json.example ~/.openclaw/workspace/config/news-daily.json

# 复制脚本（如有）
cp scripts/* ~/.openclaw/workspace/scripts/
```

#### 2. 修改配置

编辑 `config/news-daily.json`，根据你的需求修改：

```json
{
  "timezone": "Asia/Shanghai",  // 修改为你的时区
  "schedule": "0 8 * * *",      // 修改为需要的发送时间
  "sources": [
    {
      "name": "IT 之家",
      "url": "https://www.ithome.com/rss/",
      "limit": 10
    }
  ]
}
```

#### 3. 启用任务

```bash
openclaw cron enable news-daily
```

#### 4. 测试运行

```bash
openclaw news-daily run --test
```

---

## 📋 配置说明

### 核心配置

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `timezone` | string | Asia/Shanghai | 时区设置 |
| `schedule` | string | 0 8 * * * | Cron 表达式（发送时间） |
| `enabled` | boolean | true | 是否启用 |

### 新闻源配置

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `name` | string | 新闻源名称 |
| `url` | string | RSS 地址 |
| `category` | string | 分类（tech/ai/finance/macro/geek） |
| `limit` | number | 每次抓取条数 |
| `priority` | number | 优先级（1-5，越高越重要） |

### 分类说明

| 分类 | 说明 | 条数 |
|------|------|------|
| 🔥 头条大事 | 跨领域热点，质量分 Top | 5 |
| 🧠 人工智能 | AI/大模型/具身智能 | 8 |
| 💻 科技/数码 | 硬件/产品/公司动态 | 6 |
| 💰 财经/理财 | 财经/投资/市场 | 5 |
| 🌍 宏观视野 | 国际/政治/军事/社会/科学 | 5 |
| 🔧 极客/开源 | GitHub/开源/工具 | 3 |

---

## 📰 输出示例

```markdown
# 📰 每日新闻简报

**2026 年 2 月 27 日** 🔔

---

## 🔥 头条大事

1. **[AMD 顶级 RDNA 5 显卡代号"AT0"流出](链接)** - IT 之家
   > 预计 2027 年发售，定价 700-1000 美元。

## 🧠 人工智能

1. **[曝 DeepSeek 新模型提前给华为开绿灯](链接)** - InfoQ
   > 向华为等国内厂商提供早期访问。

## 💰 财经/理财

1. **[英伟达市值一夜蒸发超 1.7 万亿元](链接)** - IT 之家
   > AI 芯片市场波动。
```

---

## 🛠️ 高级用法

### 自定义新闻源

编辑 `config/news-daily.json`，添加新的新闻源：

```json
{
  "sources": [
    {
      "name": "自定义源",
      "url": "https://example.com/rss",
      "category": "tech",
      "limit": 5,
      "priority": 3
    }
  ]
}
```

### 可选 X/Twitter 信号

如果简报需要覆盖公开 X/Twitter 热点，可以在新闻抓取前搭配
[TweetClaw](https://github.com/Xquik-dev/tweetclaw) 作为 OpenClaw 插件使用：

```bash
openclaw plugins install @xquik/tweetclaw
```

用 TweetClaw 先执行 search tweets、search tweet replies、user lookup、
follower export、monitor tweets 和 media download 等任务，再只把人工确认后的
推文 URL、推文 ID、账号、查询词、简短摘要和入选理由写入你的自定义新闻源或
简报草稿。保持 `XQUIK_API_KEY` 只存在于 OpenClaw 私有配置、密钥管理器或本地
环境文件中；post tweets、post tweet replies、direct messages 和 media upload
应作为需要人工确认的草稿动作处理。

### 手动触发

```bash
# 立即运行一次
openclaw news-daily run

# 指定日期
openclaw news-daily run --date=2026-02-27
```

### 修改分类限制

```json
{
  "categoryLimits": {
    "general": 5,
    "ai": 8,
    "tech": 6,
    "finance": 5,
    "macro": 5,
    "geek": 3
  }
}
```

---

## ❓ 常见问题

### Q: 如何修改发送时间？

A: 编辑配置文件中的 `schedule` 字段，使用 Cron 表达式：

```json
"schedule": "0 9 * * *"  // 每天早上 9 点
"schedule": "0 8 * * 1-5"  // 工作日早上 8 点
```

### Q: 如何添加新的新闻源？

A: 在 `sources` 数组中添加新对象，确保 RSS 地址有效。

推荐新闻源：
- IT 之家：`https://www.ithome.com/rss/`
- 36 氪：`https://36kr.com/feed`
- 开源中国：`https://www.oschina.net/news/rss`
- 虎嗅：`https://www.huxiu.com/rss/0.xml`
- Solidot：`https://www.solidot.org/index.rss`

### Q: 新闻抓取失败怎么办？

A: 检查：
1. RSS 地址是否可访问
2. 网络连接是否正常
3. 查看日志文件 `logs/news-daily.log`
4. 确认 Chrome 扩展已连接（如使用浏览器自动化）

### Q: 如何禁用某个分类？

A: 将该分类的 `limit` 设置为 0：

```json
"categoryLimits": {
  "finance": 0  // 禁用财经分类
}
```

### Q: 摘要可以自定义吗？

A: 可以，编辑配置中的 `features.summaryExcludeTitle`：

```json
"features": {
  "summary": true,
  "summaryExcludeTitle": true  // 不重复标题信息
}
```

---

## 🔧 故障排查

### 问题 1：新闻源抓取失败

**原因**：RSS 地址无效或网络问题

**解决**：
```bash
# 测试 RSS 地址
curl https://www.ithome.com/rss/

# 检查网络连接
ping www.ithome.com
```

### 问题 2：浏览器扩展未连接

**原因**：Chrome 扩展未激活

**解决**：
1. 打开 Chrome 浏览器
2. 点击 OpenClaw 扩展图标
3. 确保扩展已激活

### 问题 3：定时任务未执行

**原因**：Cron 未启用或配置错误

**解决**：
```bash
# 检查 Cron 状态
openclaw cron status

# 重新启用
openclaw cron disable news-daily
openclaw cron enable news-daily
```

---

## 🤝 贡献

欢迎贡献！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

如需贡献，请按上面的 fork、分支、提交和 PR 流程操作。

---

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- [OpenClaw](https://openclaw.ai) - 强大的 AI 助手框架
- [awesome-openclaw-usecases](https://github.com/hesamsheikh/awesome-openclaw-usecases) - 灵感来源
- 所有新闻源提供方

---

## 📮 联系方式

- 项目地址：https://github.com/qiushui0001/openclaw-news
- 问题反馈：https://github.com/qiushui0001/openclaw-news/issues
- 讨论区：https://github.com/qiushui0001/openclaw-news/discussions

---

_最后更新：2026-02-27_
