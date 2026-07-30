# 内测反馈简报

> 把原始 **内测 / Early Access** 反馈聚类成主题、严重度、backlog 候选，并诚实写明样本局限。

**English：** See [README.md](./README.md) (primary).

## 这个 skill 做什么

- 聚类为默认 **≤7 个主题**  
- 区分 **音量 vs 严重度**  
- 提出 **P0/P1/搁置** 项  
- 写明 **n、偏差、局限**  

## 安装

```bash
npx skills add <github-user>/<repo> --skill beta-feedback-digest
```

本地：`skills/beta-feedback-digest/`。

## 选项

| 选项 | 取值 | 默认 |
|------|------|------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `horizon` | `weekly` · `milestone` · `ad-hoc` | `weekly` |
| `max_themes` | `5` · `7` · `10` | `7` |
| `include_quotes` | `true` · `false` | `true` |
| `audience` | `pm-eng` · `exec` · `beta-community` | `pm-eng` |

## 何时用

| 用 | 不用 |
|----|------|
| 周度内测优先级 | 伪统计显著性 |
| GA 前分诊 | 未经同意的公开引言 |
| 输入 PRD / changelog | 自动发社媒 |

## 交付物

主题简报 + backlog 候选 + 局限 + 下轮问题。

## 示例

见 `output/samples/beta-feedback-digest-example-01.md`。

## 许可

MIT
