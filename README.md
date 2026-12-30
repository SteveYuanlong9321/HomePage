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

本声明表达项目作者对 AI 数据使用的立场。项目现提供 Apache-2.0 与 MITNC-1.1 双许可证选择；两种许可证均仅适用于项目作者拥有版权或有权重新许可的原创内容。Apache-2.0 仍是独立许可选项，本声明及新增 MITNC-1.1 均不修改或追溯撤销此前已授予的 Apache-2.0 权利。

## Position on AI Use

As the project author, I do not welcome Anthropic or its affiliates, including Claude and Claude Code, scraping, copying, or using this project's contents for model training, fine-tuning, distillation, evaluation, or similar purposes without separate, explicit permission.

Developers and ordinary users remain welcome to learn from, research, and use this project under its applicable license. I do not object to individuals using AI tools to assist their own development. This position concerns unauthorized collection and use of project material, not ordinary users.

This statement expresses the project author's position on AI data use. The project now offers Apache-2.0 and MITNC-1.1 as alternative license options, applying only to original material owned by the project author or authorized for relicensing. Apache-2.0 remains an independent option; this statement and the addition of MITNC-1.1 do not amend or retroactively revoke rights already granted under Apache-2.0.

## 许可证 / License

本项目中由项目作者拥有版权或有权重新许可的原创代码与文档，提供以下双许可证选择：

- **Apache License 2.0（Apache-2.0）**：见 [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0)。
- **MIT + No Capture License 1.1（MITNC-1.1）**：见 [LICENSE-MITNC-1.1](LICENSE-MITNC-1.1)。这是 source-available 许可证，并非 OSI 认可的开源许可证。SPDX 标识：`LicenseRef-MITNC-1.1`。

使用者可选择并遵守其中一个适用许可证。Apache-2.0 仍然是独立许可选项；新增 MITNC-1.1 不会修改或撤销 Apache-2.0 已授予的权利。MITNC-1.1 的排除条款仅按其正文定义和条件适用，并不意味着所有 AI 公司自动被排除。

此许可范围仅限本仓库中由项目作者拥有版权或有权重新许可的原创网站代码与文档。F-Droid 仓库中的第三方 APK、应用元数据、索引、图标、截图、上游项目内容及其他第三方材料均不因本声明而自动获得上述许可，仍适用各自的许可证、条款或权利声明。

## License

Original code and documentation in this project that are owned by the project author or that the author is authorized to relicense are offered under a choice of:

- **Apache License 2.0 (Apache-2.0)**: see [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0).
- **MIT + No Capture License 1.1 (MITNC-1.1)**: see [LICENSE-MITNC-1.1](LICENSE-MITNC-1.1). This is a source-available license, not an OSI-approved open-source license. SPDX identifier: `LicenseRef-MITNC-1.1`.

Recipients may choose and comply with either applicable license. Apache-2.0 remains an independent licensing option; adding MITNC-1.1 does not amend or revoke rights already granted under Apache-2.0. The MITNC-1.1 exclusion applies only as defined by its text and conditions; it does not automatically exclude every AI company.

This license scope is limited to original website code and documentation in this repository that the project author owns or is authorized to relicense. Third-party APKs, app metadata, indexes, icons, screenshots, upstream project content, and other third-party materials in the F-Droid repository are not automatically covered and remain subject to their own licenses, terms, and rights notices.
