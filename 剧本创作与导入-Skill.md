# 剧本创作与导入 Skill

本页介绍两个可以下载给外部 AI 使用的 Skill，以及站内 Agent 如何调用同一套能力。想把已有文档转成剧本，见 [[剧本与内容]] 的「导入文档」；想从零和 AI 一起写 CoC 7e 剧本，继续看下面。

## 一、两个 Skill 的区别

| Skill | 用途 | 输入 | 输出 |
| --- | --- | --- | --- |
| `scenario-import` | 把已有剧本（小说、模组、Word/PDF/TXT）转成可导入剧本包 | 原始文稿 | `<剧本名>.veil-scenario.json` |
| `scenario-create` | 与玩家协作从零创作全新 CoC 7e 剧本 | 创作简报、玩家确认的设定 | `<剧本名>.veil-scenario.json` |

两个 Skill 共用同一种剧本包格式（`the-veil-scenario-bundle`），产出的 JSON 都可以直接在网页「剧本」页右上角点「导入剧本」，在弹出的「选择导入方式」里选「导入剧本包」并选择 `.json` 上传；也可以交给站内 Agent 通过 `scenarios.import_script` 生成预览。同一个入口选「导入剧本文档」则上传 `.doc/.docx/.pdf/.txt/.md`，走文档导入流程。

## 二、下载与安装

两个 Skill 都以普通目录随仓库发布，不需要安装器：

- `scenario-import`：[GitHub 浏览](https://github.com/Nobook1121/The-Veil/tree/main/skills/scenario-import)
- `scenario-create`：[GitHub 浏览](https://github.com/Nobook1121/The-Veil/tree/main/skills/scenario-create)

在 GitHub 页面点「Code → Download ZIP」下载整个仓库，解压后把 `skills/` 下对应目录复制到你的 AI 助手的 Skill 目录即可。也可以直接读取目录里的 `SKILL.md` 作为系统提示或项目规则。

两个目录的结构相同：

```text
skills/scenario-import/  或  skills/scenario-create/
├─ SKILL.md                       入口：工作流程与自检清单
├─ references/
│  ├─ coc7-authoring.md          CoC 7e 创作规范（create 独有）
│  ├─ bundle-schema.md           剧本包字段、触发器、战斗、结局写法
│  └─ prompts.md                 分阶段协作提示词
└─ scripts/
   └─ validate_bundle.py         导入前自检（只依赖 Python 标准库）
```

> `scenario-create` 会在 `SKILL.md` 开头明确要求 Agent 记住：**这是 CoC 7e 剧本，不是 DND**。如果 Agent 写出等级、AC、法术位、d20 检定等 DND 概念，属于跑偏，需要纠正。

## 三、用外部 AI 创作或转换

### 创作新剧本

1. 把 `skills/scenario-create` 目录交给你的 AI 助手（或把 `SKILL.md` 作为项目规则）。
2. 告诉它：「用 scenario-create，和我一起写一个 CoC 7e 剧本」。
3. Agent 会先问创作简报（主题、时代、人数、基调、时长、结局、内容红线），再给一页大纲；你确认后才写正文。
4. 完成后让它输出 `.veil-scenario.json`，并运行：

```bash
python scripts/validate_bundle.py 剧本名.veil-scenario.json --fix -o 剧本名.fixed.json
```

`ERROR` 必须修完，`WARN` 逐条确认。把 `剧本名.fixed.json` 拿到网站导入。

### 转换已有文档

1. 把 `skills/scenario-import` 目录交给 AI。
2. 提供原文（或让 AI 读取文档）。
3. Agent 会先剔除作者吐槽、目录、广告等无关内容，再分模块、生成世界书与图谱。
4. 同样用 `validate_bundle.py` 自检后交付 `.veil-scenario.json`。

## 四、站内 Agent 怎么用

站内 Agent 不需要下载目录，能力已经接进工具集：

- `scenarios.create_guide`：读取创作 Skill。`section=skill` 读总流程，`section=coc7` 读 COC7 规范，`section=bundle` 读剧本包字段，`section=prompts` 读分阶段提示词。
- `scenarios.import_script`：传 `bundle` 时只做校验、修复与预览；传 `content` 时执行完整 AI 导入链路。
- `scenarios.validate` / `scenarios.repair`：对已有剧本包做确定性检查与修复。

当工具清单里存在 `scenarios.create_guide` 时，站点会给 Agent 注入「剧本创作模式」提示：先读规范、一次只问一组问题、先大纲后正文、不替玩家拍板，最后用导入工具生成待确认预览——不会直接声称「已创建剧本」。

## 五、测试剧本

仓库内置一份专门用来验证系统能力的测试剧本：

[COC7-测试剧本-裂隙回廊](https://github.com/Nobook1121/The-Veil/tree/main/docs/样本)

它覆盖以下测试项：

- **图谱结构**：4 个房间（门厅、图书馆、地窖、祭坛室）、3 件物品、4 条线索、3 名 NPC；`contains` 表示物品/线索归属，`inhabits` 表示 NPC 常驻，`relationship` 表示 NPC 与 NPC 的关系，`knows` 表示 NPC 知道哪条线索。
- **硬门控**：图书馆 → 地窖的 `portal` 需要黄铜钥匙（flag `has_key`），没有钥匙时出口应显示为 blocked。
- **战斗轮**：管家、邪教徒、妹妹三组 CoC 7e 数值（HP、DEX、技能、武器）可直接用于 `combat.start`。
- **触发器**：进入图书馆、读到日记、管家开口、祭坛检定成功、厄运时钟达到 3、手动关键词「开始仪式」、进入地窖；其中多个触发器带 Markdown 富文本（标题、引用、列表、表格）。
- **结局**：封印（线索 + 两枚 flag）、逃脱（到过地窖或读到日记）、厄运（时钟达到 4）。三个结局都有 `completion`，可在运行态观察 ready 状态。

导入后建议按剧本内的「测试说明」模块走一遍：门厅取灯与信件 → 图书馆搜书桌 → 地窖验尸 → 祭坛研究并取匕首 → 执行仪式 → 观察三个结局。

## 六、相关页面

- [[剧本与内容]]：手动创建、文档导入、世界书与触发器资源。
- [[剧本图谱与校验修复]]：世界树、图谱、校验报错与修复。
- [[剧本格式]]：剧本存储格式与图谱字段。
- [[API-文档]]：`POST /api/scripts/import/bundle` 等接口。
