---
name: character-consistency
description: 为 AI 短片生成人物一致的提示词。当用户要创建角色设定、写分镜/镜头提示词、生成定妆照或三视图提示词、或检查角色是否前后一致时使用。
---

# 人物一致性助手

本项目是 AI 短片，主力工具是 **LibTV**（节点式 AI 视频平台）。所有角色设定在 `characters/<ID>/bible.md`，方法论见 `docs/character-consistency.md`。

## 新建角色
1. 复制 `characters/_template/bible.md` 到 `characters/<ID>/bible.md`。
2. 向用户确认缺失信息，尤其是**独特记号**和**服装颜色**。
3. 写出英文“固定提示词块”，顺序：年龄性别 → 脸型五官 → 独特记号 → 发型 → 体型 → 服装（具体颜色）→ 配饰。
4. 提醒用户把三视图存入 LibTV 主体库，主体名用角色 ID。
5. 同时输出三条定妆提示词：正面半身照、三视图（`character turnaround sheet, front view, side view, back view, white background`）、表情表（`expression sheet, happy, angry, sad, surprised`）。

## 写镜头提示词
- 结构：`[风格块] + [角色块原文] + [动作/表情] + [场景] + [镜头/机位/光线]`。
- 角色块必须**逐字复制** bible.md 中的固定块，不得改写或使用同义词。
- 风格块全片统一；若 `docs/` 或 `shots/` 中已有风格块，沿用它。
- 默认按 LibTV 给出操作提示：在该镜头的生图/视频节点开启"主体锁定"并选择对应主体库角色；所选模型不支持主体库时，提示把 `refs/front.png` 拖入节点作为角色参考图。
- 镜头提示词里不得另写外貌描述，避免与主体库人设冲突。
- 用户换用其他工具时，再按该工具给出参考参数（如 Midjourney `--oref`）。
- 视频镜头建议 3–5 秒，用首帧图生视频。

## 一致性检查
对照 bible.md，逐条列出提示词或用户描述中与设定冲突的地方（发型、服装颜色、记号缺失、同义词替换），并给出修正版。
