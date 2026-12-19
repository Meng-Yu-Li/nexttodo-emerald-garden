# 翡翠花园 · Emerald Garden

> NextTodo 极繁宫廷植物园主题插件 · v1.1.0

把 NextTodo 搬进一座鎏金的翡翠宫廷植物园：象牙白的白玫瑰花拱垂着香槟金藤蔓与巴洛克卷草纹，蝴蝶在花叶间穿行，阳光从穹顶洒进满庭繁花。相比留白清新的草地，这一版走的是**复杂、繁荣、华丽**的极繁路线——每一屏都像一幅被金框装裱的植物园油画。

## 亮点

- **双套明暗**：
  - 浅色「翡翠晨园」：象牙宣纸底配深翡翠文字与香槟金点缀，顶部是金线卷草花框与层叠白玫瑰，两侧与底部是繁茂的玫瑰、绣球、藤蔓与蝴蝶；
  - 深色「翡翠夜庭」：墨绿夜色里的宫廷花园，白玫瑰与蝴蝶泛着暖光，暗绿枝叶用鎏金勾边，深绿卡片配金色勾选框与金调标签。
- **双套花色**：在外观 → 主题选项 → 花色里切换：
  - **翡翠鎏金**：祖母绿 + 象牙白 + 香槟金，正统宫廷植物园；
  - **紫藤鎏金**：冷调紫藤紫与淡金，像暮色里垂落的紫藤长廊（背景插画仍为同一座花园，界面强调色转为紫藤）。
- **新艺术花结图标**：23 个圆润新艺术风线性图标，包括卷藤叶片（接下来）、藤蔓日历、叶卷须文件夹、八瓣花结（插件）、星形齿轮（设置）、带卷尾的勾、金铃提醒、菱形孔标签等；插件图标是深翡翠圆角底、双层金环与六瓣象牙白花。
- **金框花束空态**：空状态是一枚带金色描边的圆角花束徽章，浅色为白玫瑰花束，深色为金藤花环中的发光白花。
- **宫廷质感**：卡片 18px / 控件 12px / 弹窗 24px 圆角；卡片内嵌香槟阴影；玻璃回弹控件与舒缓弹跳（108%）；标题字重 600、字距 5；完成任务触发 `burst` 动效与深绿金字的「撤销」提示条。
- **竖琴风铃音效**：完成、解锁、清空三段原创合成音效——竖琴琶音、金铃轻响、水滴与鸟鸣微风，WAV 格式。
- **14 个宝石色文件夹**：玫瑰红、琥珀橙、古金、祖母绿、孔雀青、紫藤紫、牡丹粉、胡桃棕……像花园里的花色标牌。

## 预览

| 手机浅色 | 手机深色 | 手机详情 |
| --- | --- | --- |
| `screenshots/phone-light.png` | `screenshots/phone-dark.png` | `screenshots/phone-detail.png` |

| 电脑浅色 | 外观与花色 |
| --- | --- |
| `screenshots/desktop-light.png` | `screenshots/appearance.png` |

## 安装

1. 下载发布包 `NextTodo-翡翠花园主题-1.1.0.zip`（也可在 GitHub Releases 下载）。
2. 打开 NextTodo →「我」→「插件」→「添加插件」→「从文件安装」，选择这个 zip。
3. 前往「我」→「外观」→ 点选「翡翠花园」。
4. 在「主题选项 → 花色」里选择「翡翠鎏金」或「紫藤鎏金」；在「明暗」里选择跟随系统 / 浅色 / 深色。

电脑端可在「账号和设置」里找到插件与外观。

## 开发

```bash
npm install
npm run build        # 生成 dist/plugin.zip
npm run check -- --strict
```

主题为纯清单插件（`plugin.json` + 图片 / 字体 / 图标 / 音效），无需页面脚本。目录结构：

- `plugin.json`：主题清单、配色、样式与素材引用
- `images/`：花园背景、页眉、空态花束插画（WebP）
- `fonts/`：站酷小薇体 WOFF2 与 OFL 授权文本
- `icons/`：23 个主题图标 SVG 与插件图标 `icon.svg`
- `sounds/`：`done.wav`、`unlock.wav`、`clear.wav`
- `screenshots/`：真机验证截图（390×844 手机、1280×860 电脑）
- `.github/workflows/release.yml`：推送 `v*` 标签后自动构建并创建 GitHub Release

发布前请在 GitHub 仓库打与 `plugin.json` 版本一致的标签（例如 `v1.1.0`），标签说明会作为更新日志展示。

## 素材与字体授权

- **插画**：本主题中的花园背景、白玫瑰花拱、金藤页眉与空态花束插画为 AI 生成后经本地处理（等比缩放、分段淡出、圆角透明蒙版）制作，可随本插件一并使用与分发。
- **图标与音效**：SVG 图标与 WAV 音效均为本项目原创生成（音效为 Python 合成）。
- **字体**：标题与正文均使用 **站酷小薇体（ZCOOL XiaoWei）**，采用 SIL Open Font License 1.1 授权，可免费用于个人及商业用途，包括嵌入本主题并随插件分发；不得单独出售字体本身。本项目仅将官方 TTF 转换为 WOFF2 以便加载，未修改字形（本插件用法为免费商用，无需另行付费；若你计划二次修改字形再分发，请遵守 OFL 的同名与开源条款）。

  Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei)

  授权原文位于 `fonts/OFL-ZCOOLXiaoWei.txt`，全文如下：

```text
Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei/)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## License

主题清单、图标与音效代码采用 MIT License（见 `LICENSE`）；字体部分遵循上方 SIL OFL 1.1。
