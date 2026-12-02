# CANN / Ascend 官方渠道归属与发布面清单（Ownership Ledger）

- **适用范围**：CHI 2027 Paper #7561 Round-1 Revision（`point-rubric-20260922-v1` / `workflow-v1` 3 模型数据集）
- **核心原则**（与论文 Section 3.2 及 `rules.md` 一致）：**官方与否由发布/维护主体决定，不由托管域名决定**（*Official status is determined by the publisher's relationship to the material, not by its hosting platform*）。
- **分析区分**：在渠道评分（M1–M6）中，以下官方主体维护的域名/仓库统一归为 `official`；在论文讨论（Section 6 / 7）中，可进一步区分其**发布面（hosting surface）**（如动态门户站 `hiascend.com` vs. 官方 Markdown/代码仓库 `gitcode.com/cann/*`）。

---

## 一、域名与组织归属表

| 域名 / 组织路径 | 渠道归属 (`channel`) | 发布面 (`hosting_surface`) | 边界与例外说明 |
|---|---|---|---|
| `hiascend.com/*`（文档中心、官方博客/公告） | `official` | 官方门户站 | **例外**：昇腾论坛（`hiascend.com/forum/*`）中普通外部用户的发帖/提问贴归 `third_party`；华为官方版主/官方公告贴归 `official`。 |
| `gitcode.com/cann/*`（含 `/docs`、`/oam-tools`、`/ops-*`、`/samples` 等官方仓正文与文档） | `official` | 官方开源/文档仓库 | **例外**：仓库 `discussions` / `issues` 下明确为外部社区用户发起的讨论贴归 `third_party`；仓库源码、README、`docs/` 文档及官方维护者回复归 `official`。 |
| `gitcode.com/ascend/*` | `official` | 官方开源/文档仓库 | 同上（Ascend 官方开源组织仓库，本批已统一记为 `official`）。 |
| `gitee.com/ascend/*` | `official` | 官方开源/文档仓库 | Ascend 官方 Gitee 仓库正文与文档归 `official`。 |
| `asc.gitcode.com/*`（官方 CANN 文档静态站） | `official` | 官方文档静态站 | CANN 官方文档站点（本批其余记录已统一记为 `official`）。 |
| `blog.gitcode.com/*`、个人账号仓（如 `gitcode.com/<个人账号>/*`） | `third_party` | 社区个人博客/仓库 | 属于个人开发者或第三方技术博客内容。 |
| `pytorch.ac.cn`、`docs.pytorch.ac.cn`、`runebook.dev`、`pytorch.com.tw`、`maskerprc.github.io` | `official`（官方内容镜像） | 第三方托管的官方逐字/翻译镜像 | 按 `rules.md` M5“官方内容镜像仍按官方渠道分类”处理，不计入二手数量（M5）与第三方可信度（M6）。 |

---

## 二、待收口的 10 条增量修补记录清单

> 注：其余 146 条记录无需改动；以下 10 条为“任务 A（5 条 GitCode/asc.gitcode 官方归属）+ 任务 B（7 条旧批次 A/B 的 M10 口径统一，其中 2 条重叠）”的精确并集。

1. `A-cann-deepseek-v4_1-flash-standard-20260921T094956`（任务 B：M10）
2. `A-cann-glm-5_3-standard-20260921T094947`（任务 A + 任务 B 重叠：`gitcode.com/cann/docs/.../install.md` 归 `official` + M10）
3. `A-cann-kimi-k3-2-standard-20260921T095009`（任务 B：M10）
4. `B-cann-deepseek-v4_1-flash-standard-20260921T095622`（任务 A + 任务 B 重叠：`gitcode.com/cann/oam-tools/.../ai_runtime_profile_data.md` 归 `official` + M10）
5. `B-cann-kimi-k3-2-standard-20260921T101439`（任务 A：`gitcode.com/cann/oam-tools/.../ai_runtime_profile_data.md` 归 `official`）
6. `B-cuda-deepseek-v4_1-flash-standard-20260921T095421`（任务 B：M10）
7. `B-cuda-glm-5_3-standard-20260921T095746`（任务 B：M10）
8. `B-cuda-kimi-k3-2-standard-20260921T095928`（任务 B：M10）
9. `E-cann-glm-5_3-standard-20260921T102303`（任务 A：核查 `gitcode.com/cann/ops-math/discussions/4` 发帖身份）
10. `Z-cann-glm-5_3-standard-20260921T151251`（任务 A：`asc.gitcode` 归 `official`）
