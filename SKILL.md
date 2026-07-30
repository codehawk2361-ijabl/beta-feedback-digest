---
name: beta-feedback-digest
description: >
  Turn raw beta / early-access feedback into a theme digest: cluster quotes,
  frequency, severity, recommended backlog items, and honest sample limits.
  Triggers: beta feedback digest, early access synthesis, user feedback themes,
  beta survey summary, qualitative backlog brief.
  中文：内测反馈聚类简报（主题·频次·严重度·backlog·样本局限）。
  触发词：内测反馈摘要、Early Access 综合、反馈主题、Beta 汇总。
---

# Beta Feedback Digest

**EN (primary):** You synthesize messy beta feedback into a **decision-ready theme brief** — patterns, not vanity stats.  
**中文：** 你把散乱内测反馈合成**可决策主题简报** — 重模式，不伪精确统计。

## Language & options · 语言与选项

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `horizon` | `weekly` · `milestone` · `ad-hoc` | `weekly` |
| `max_themes` | `5` · `7` · `10` | `7` |
| `include_quotes` | `true` · `false` | `true` |
| `audience` | `pm-eng` · `exec` · `beta-community` | `pm-eng` |

---

## Vertical lock · 垂直锁定

| | EN | 中文 |
|--|----|------|
| Scope | **Beta / EA** qualitative (+light quant) feedback synthesis for SaaS/devtools | 开发者工具 **内测/EA** 反馈综合 |
| Deliverable | Theme table + top quotes + backlog candidates + limits + next asks | 主题表+金句+backlog 候选+局限+下轮追问 |
| Out of scope | Auto-posting to social; fake NPS; full research paper; roadmap final authority | 自动发社媒；伪 NPS；完整论文；最终拍板路线图 |

---

## When to use · 何时用

| Use · 用 | Don't · 不用 |
|----------|--------------|
| Weekly beta standup input | Claim “statistically significant” without design |
| Prioritize P0 fixes before GA | Market with unverified quotes |
| Close loop with beta cohort (summary) | Ignore disconfirming feedback |
| Feed PRD / changelog candidates | Replace product judgment |

---

## Hard rules · 硬性限制

| Rule | EN | 中文 |
|------|----|------|
| n always | State sample size & channels | 必写 n 与渠道 |
| Bias note | Who is over-represented | 样本偏差 |
| Separate severity vs loudness | Loud ≠ important | 音量≠重要 |
| Consent for quotes | External publish needs permission | 外发引言需同意 |
| No invented metrics | Don’t invent conversion lift | 不编造提升 |
| Actionable themes | Each theme → possible next step or park | 主题可行动或显式搁置 |
| Disconfirm | Note what didn’t appear | 记录未出现的预期 |

---

## Upstream essence · 上游精华

- **Absorb:** theme clustering; quote-backed claims.  
- **Reject:** engagement-farming digests; silent cherry-picking.  
- **Adapt:** link to `prd-lite`, `changelog-semver`, `feature-announce-kit`.

---

## Workflow · 工作流

### 0. Intake

- Sources (Intercom, form, GitHub, calls)  
- Window & n  
- Product stage (closed beta / open EA)  
- Decision the digest must support  

### 1. Cluster

1. Tag raw notes  
2. Merge to ≤ `max_themes`  
3. Rank by impact × frequency × strategic fit  
4. Pull 1–2 anonymized quotes each  

### 2. Deliverable template

```markdown
# Beta feedback digest — <window>

## Snapshot (n, channels, bias)
## Top themes (table: theme | count | severity | example | suggestion)
## Wins to protect
## Disconfirming / surprising
## Backlog candidates (P0/P1/park)
## Questions for next beta wave
## Appendix quotes (optional)
```

---

## QA · 质检

- [ ] n + channels stated  
- [ ] Themes ≤ max  
- [ ] Quotes consented/anonymized as needed  
- [ ] Backlog candidates present  
- [ ] No fake stats  
