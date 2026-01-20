# web-to-note

> 🔗 给链接 → AI 分析对你的价值 → 生成个性化笔记

Claude Code Skill，让 AI 不只是"摘要链接"，而是**理解你的知识体系后，告诉你这个链接对你有什么用**。

## 核心理念

大多数工具只做摘要。但真正有价值的笔记应该回答：

> **这个内容对"我"有什么用？能和我已有的知识产生什么连接？**

## 工作流程

```
1. 先扫描你的 Slipbox → 理解你的知识体系
2. 抓取链接内容
3. 分析：这个内容对你有什么价值？
4. 生成个性化笔记，自动关联已有笔记
```

## 安装

```bash
npx add-skill dingxiaowei/web-to-note
```

## 使用

```
保存这个链接：https://example.com/article
```

## 生成示例

```markdown
# MCP认证模式

#status/seedling #type/howto #source/web

## 对我的价值

正好解决 xhs-mcp 的 Cookie 问题，补充 [[核心技术栈]] 的 MCP 部分。

## 关联笔记

- [[核心技术栈]] - MCP生态章节可补充
```

## 支持的链接

| 类型 | 方式 |
|------|------|
| 普通网页 | WebFetch |
| 抖音/微信 | dev-browser |
| GitHub | raw URL |
| PDF | pdf skill |

## License

MIT
