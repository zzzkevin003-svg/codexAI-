# AI 短片人物一致性研究笔记

目标：同一角色在每个镜头里**脸、发型、体型、服装、配色**都不变。

## 0. LibTV 专用流程（本项目主力工具）

> 以下来自第三方教程整理，LibTV 界面和功能名称可能随版本变化，以实际界面为准。

1. **建角色资产**：按 `characters/<ID>/bible.md` 写人设卡（越具体越好，例如"菱形脸、左眼下一颗痣"，不要只写"漂亮"）。
2. **生成定妆三视图**：用生图节点出正 / 侧 / 背三视图，挑最满意的一组。
3. **存入主体库**：把三视图（或一段角色视频）创建为主体。主体库在可灵 O1 / O3 等模型上可用。
4. **每个镜头开启"主体锁定"**：生图节点、分镜节点、视频节点的参数面板里打开主体锁定，选择对应角色。
5. **参考图兜底**：不支持主体库的模型，就把同一张主角参考图拖进该镜头节点，作为角色特征约束。
6. **分镜描述不与人设冲突**：镜头提示词只写动作、表情、场景、机位，外貌直接复制人设卡的固定块，不要另写一套。
7. **节点式复用**：把"风格块 + 角色块"做成固定节点 / 模板，所有镜头从它连出，避免手抄出错。

## 1. 核心方法：先锁定，再生成

一致性不是靠一句提示词，而是靠一条流程：

1. **角色设定（Character Bible）**：用文字写死角色的固定特征（见 `characters/_template/`）。
2. **定妆照 / 角色参考图**：生成一张满意的正面半身照，再做**三视图**（正面 / 侧面 / 背面）和**表情表**。这些图之后会当作所有镜头的参考。
3. **分镜出图（首帧）**：每个镜头先用参考图生成**静帧**，确认没问题再拿去做视频。
4. **图生视频**：用首帧（必要时加尾帧）生成视频，不要直接用文生视频。
5. **检查与修补**：逐镜对照定妆照，脸不对的用换脸 / 局部重绘修补。

> 原则：**能用参考图就不要只靠文字；能用图生视频就不要用文生视频。**

## 2. 命令词（提示词）写法

### 2.1 固定角色描述块（每个镜头原样复制，一个字都不改）

```
[角色ID: LIN]
a 25-year-old East Asian woman, oval face, single-fold eyes, small mole under left eye,
shoulder-length straight black hair with blunt bangs, slim build, 165cm,
wearing a mustard-yellow trench coat over a white turtleneck, dark blue jeans, white sneakers,
silver hoop earrings
```

要点：
- **顺序固定**：年龄性别 → 脸型五官 → **独特记号**（痣、疤、发色挑染）→ 发型 → 体型 → 服装（含颜色）→ 配饰。
- **独特记号**最能帮模型和观众认出同一个人，至少写 1–2 个。
- 颜色写具体（`mustard-yellow`，不要只写 `yellow`）。
- 不要在不同镜头里换同义词（`trench coat` 不要有时写成 `coat`）。

### 2.2 镜头提示词结构

```
[风格块] + [角色描述块] + [动作/表情] + [场景] + [镜头/机位/光线]
```

示例：
```
cinematic film still, 35mm, soft teal-orange grading,
[LIN 角色块],
she looks back over her shoulder with a faint smile,
rainy night street in Shanghai, neon reflections,
medium close-up, eye level, shallow depth of field
```

### 2.3 风格块也要固定

整部片子用同一个风格块（画风、胶片、调色、镜头），否则角色脸会随风格漂移。

### 2.4 负面提示词（支持的工具）

```
different person, changing face, extra fingers, deformed face, multiple people,
inconsistent outfit, different hairstyle
```

## 3. 各工具的“参考图”功能（参数可能随版本更新，使用前查官方文档）

| 工具 | 一致性功能 | 用法要点 |
|---|---|---|
| **LibTV** | 主体库、主体锁定、参考图约束、三视图 | 见第 0 节 |
| Midjourney V7 | Omni Reference `--oref <图链接> --ow 100` | `--ow` 越高越像，风格化强时调高 |
| Midjourney V6 | Character Reference `--cref <图链接> --cw 100` | `--cw 0` 只保留脸，`100` 连服装一起 |
| Nano Banana（Gemini 图像） | 多图输入 + 对话式编辑 | 上传定妆照，用 "keep the same person" 改场景 |
| Flux Kontext | 指令式编辑 | "the same woman, now sitting in a café" |
| 即梦 / Seedream | 主体参考、多图参考 | 上传定妆照，勾选人物/主体一致 |
| 可灵 Kling | 多图参考（Elements）、首尾帧 | 上传 1–4 张角色图生成视频 |
| Vidu | 参考生视频（Reference to Video） | 多张参考图锁定人物 |
| 海螺 Hailuo | 主体参考 | 单张清晰正面照效果最好 |
| Runway Gen-4 | References | 角色图 + 场景图组合 |
| Veo 3 | Ingredients to video | 多个“素材”组合成镜头 |
| Sora 2 | Cameo（角色客串） | 适合固定真人/角色形象 |
| ComfyUI / SD | **LoRA 训练**、IP-Adapter、PuLID、InstantID | 最强最稳：用 15–30 张角色图训练专属 LoRA |

## 4. 最稳的进阶方案：训练角色 LoRA

适合主角出镜多的短片：
1. 用参考图工具生成 15–30 张同一角色、不同角度/表情/光线的图（挑最像的）。
2. 统一打标（触发词如 `lin_char`），在 Flux / SDXL 上训练 LoRA。
3. 出图时写 `lin_char, ...`，再配合 PuLID/InstantID 锁脸。

## 5. 常见问题与对策

| 问题 | 对策 |
|---|---|
| 脸在视频后半段变形 | 缩短镜头（3–5 秒），用首尾帧都是同一角色的静帧 |
| 侧脸/背面不像 | 参考图里一定要有三视图 |
| 服装颜色漂移 | 角色块写具体颜色，必要时调色统一 |
| 两人同框时脸混淆 | 每人分别生成后合成，或用支持多主体参考的工具，并在提示词中写清左右位置 |
| 风格切换后不像 | 全片固定风格块 |

## 6. 工作目录约定

```
characters/<角色ID>/
  bible.md          # 角色设定 + 固定提示词块
  refs/             # 定妆照、三视图、表情表
shots/              # 分镜提示词与首帧
```
