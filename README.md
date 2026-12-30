# Steve 的小站 · HomePage

Steve 的个人主页源码，使用静态 HTML/CSS 构建，并通过 GitHub Pages 发布。

让安卓保持开放！访问：[![Keep Android Open](https://shields.io)](https://keepandroidopen.org)

## 网站地址

- 个人主页：<https://steve0309.dpdns.org/>
- GitHub 仓库：<https://github.com/SteveYuanlong9321/HomePage>

## 页面内容

- `index.html`：个人主页与项目入口
- `style.css`：网站公共样式
- `author.html`：作者社交主页
- `coolapk.html`：酷安主页与二维码页面
- `android-open.html`：Android 开发者验证与 APK 安装政策说明页
- `assets/coolapk-qr.svg`：酷安二维码资源
- `fdroid/`：F-Droid 仓库发布目录（由 GitHub Actions 自动生成）
- `.github/workflows/fdroid-repo.yml`：自动构建 Tickets 与 AppSpace 仓库索引

## 项目入口

- **AppSpace（应用空间）**：<https://steveyuanlong9321.github.io/AppSpace/>
- **Tickets（票据）**：<https://steveyuanlong9321.github.io/Tickets/tickets/>
- **个人 F-Droid 仓库（迁移目标）**：<https://steve0309.dpdns.org/fdroid/repo/>
- **GitHub 个人主页**：<https://github.com/SteveYuanlong9321>

## 部署说明

此仓库使用 GitHub Pages 发布，发布来源为 `main` 分支的根目录。更新网站文件并提交到 `main` 后，GitHub Pages 会自动构建和部署。

自定义域名 `steve0309.dpdns.org` 专用于个人主页；AppSpace 与 Tickets 使用各自的 GitHub Pages 项目地址。


F-Droid 仓库迁移与启用步骤见 [`fdroid/README.md`](fdroid/README.md)。

## 关于 AI 使用的立场

作为项目作者，我不欢迎 Anthropic 及其关联主体（包括 Claude、Claude Code 等服务）未经单独明确许可，抓取、复制或将本项目内容用于模型训练、微调、蒸馏、评估或其他类似用途。

我支持开发者和普通用户在遵守适用许可证的前提下，自主学习、研究和使用本项目，也不反对个人使用 AI 工具辅助开发。本声明针对的是未经许可的数据获取与使用行为，并非对普通用户的限制。

本声明表达项目作者对 AI 数据使用的立场；**它不修改本仓库现有 LICENSE 的条款，也不追溯撤销此前已经授予的许可证权利**。如未来调整项目许可证，将另行明确说明适用范围与生效方式。

## Position on AI Use

As the project author, I do not welcome Anthropic or its affiliates, including Claude and Claude Code, scraping, copying, or using this project's contents for model training, fine-tuning, distillation, evaluation, or similar purposes without separate, explicit permission.

Developers and ordinary users remain welcome to learn from, research, and use this project under its applicable license. I do not object to individuals using AI tools to assist their own development. This position concerns unauthorized collection and use of project material, not ordinary users.

This statement expresses the project author's position on AI data use. **It does not amend the terms of the repository's existing LICENSE or retroactively revoke rights already granted under that license.** Any future license change will be documented separately, including its scope and effective date.
