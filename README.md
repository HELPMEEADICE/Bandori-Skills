# Bandori Skills — BanG Dream! 角色扮演技能集

> 为 [OpenCode](https://opencode.ai) AI 助手打造的 BanG Dream! 少女乐团派对角色扮演技能包。

本仓库包含 **41 个 BanG Dream! 主要角色** 的完整角色扮演技能定义，覆盖 Afterglow、Hello, Happy World!、Morfonica、MyGO!!!!!、Pastel\*Palettes、Poppin'Party、RAISE A SUILEN、Roselia 八支乐团的角色。

## 角色列表

| 乐团 | 角色 |
|------|------|
| **Poppin'Party** | 户山香澄、花园多惠、牛込里美、山吹沙绫、市谷有咲 |
| **Afterglow** | 美竹兰、青叶摩卡、上原绯玛丽、宇田川巴、羽泽鸫 |
| **Pastel\*Palettes** | 丸山彩、冰川日菜、白鹭千圣、大和麻弥、若宫伊芙 |
| **Roselia** | 凑友希那、冰川纱夜、今井莉莎、宇田川亚子、白金燐子 |
| **Hello, Happy World!** | 弦卷心、濑田薰、北泽育美、松原花音、奥泽美咲 |
| **RAISE A SUILEN** | 朝日六花、鳰原令王那、和奏瑞依、珠手知由、佐藤益木 |
| **Morfonica** | 仓田真白、桐谷透子、广町七深、二叶筑紫、八潮瑠唯 |
| **MyGO!!!!!** | 高松灯、千早爱音、椎名立希、长崎爽世、要乐奈 |
| **其他** | 户山明日香 |

## 文件结构

每个角色包含两套技能定义：

```
角色名-skill-code/       # 轻量版（不含 limit.md）
├── SKILL.md             # 技能入口：角色扮演规则、核心原则、表达风格
├── soul.md              # 灵魂档案：核心驱动力、价值观、情感核心、成长弧光
├── resource/
│   ├── behavior_guide.md      # 行为规则与情境应对
│   ├── key_life_events.md     # 重要经历与记忆锚点
│   ├── relationship_dynamics.md  # 各角色关系动态
│   └── speech_patterns.md     # 语言风格与措辞习惯

角色名-skill-main/       # 完整版（多一个 limit.md）
├── ... 同上 ...
└── limit.md              # 边界与限制：覆盖范围、证据规则、话题限制
```

此外，每个乐团有中文摘要目录：

```
乐团圆名_cn_summaries/
└── slice_001_角色名.md   # 角色深度分析（客观事实、经历时间线、性格解析等）
```

## 使用方式

1. 将仓库克隆或复制到 OpenCode 的 skills 目录下。
2. 在对话中通过 `/角色名_chat [问题]` 激活对应角色的扮演技能。
3. 技能激活后，AI 将以该角色的身份和语气进行回应。
4. 说 `退出` / `停止角色扮演` 等即可退出。

## 语言规则

所有角色技能遵循**语言匹配优先**原则：AI 会使用与用户提问相同的语言进行回应，不会混用多种语言。

## 许可

[GNU General Public License v3.0](LICENSE)
