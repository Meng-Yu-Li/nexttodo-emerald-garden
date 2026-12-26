# 翡翠花园 · 开发维护说明

这个文件给维护者看，不打进插件包。用户安装与设置见 [README.md](README.md)。

## 基本情况

- 类型：视觉主题
- 当前版本：1.2.3
- 接口版本：api 1.7
- GitHub 仓库：https://github.com/Meng-Yu-Li/nexttodo-emerald-garden
- 最新发布包：`..\_发布包\翡翠花园-1.2.3.zip`
- 主题简介：繁花翡翠花园主题，鎏金藤蔓、层叠玫瑰与竖琴金铃。

## 目录说明

- `plugin.json`：主题定义、配色、主题选项、截图与字体。
- `images/`、`icons/`、`fonts/`、`sounds/`：背景图、图标、字体与音效素材。
- `screenshots/`：插件市场展示截图。
- `README.md` / `README.en.md`：中英文用户说明。

## 构建与发布

没有 `package.json`，使用官方 CLI 构建和检查：

```sh
npx @nexttodo/plugin@1.7.0 build
npx @nexttodo/plugin@1.7.0 check dist/plugin.zip --strict
```

更新 `plugin.json` 的 `version` 后提交，打 `vX.Y.Z` 标签推送，由 `.github` 里的工作流构建 Release。

## 注意事项

- 修改配色或字体后必须重跑 `check --strict`，确认浅色、深色对比度全部通过。
- 截图需为真实 NextTodo 界面，字体和背景素材需保持版权合规。