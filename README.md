# Iris 主题模板

给 [Iris](https://github.com/Alpenl/iris) 做主题的起点。主题是纯声明式的：只有一个 `plugin.json`，不写代码，也不运行任何插件代码。点右上角 **Use this template**，在你自己的账号下建一个仓库。

*English below.*

## 第一次改名

| 文件 | 改什么 |
|---|---|
| `plugin.json` | `id`（推荐 `<你的用户名>.<名称>`，不能用 `iris.*`）、`name`、`description`、`author`、`theme.name` |
| `LICENSE-MIT` | 版权行换成你的名字（或换成你想用的许可证） |
| `README.md` | 换成你的主题说明，最好附一张截图 |

`id` 还是 `yourname.*` 时，发版工作流会拒绝发布，防止忘改。

## 调颜色

改 `plugin.json` 里 `theme` 下的颜色、圆角和行高等字段，每个键的含义见 [主题参考](https://iris-plugins.github.io/iris-website/reference/theme/)，完整示例可以参考 [Slate](https://github.com/iris-plugins/iris-plugin-slate)。

```bash
python3 pack.py       # 打包到 dist/<id>-v<version>.irisplugin 和 dist/SHA256SUMS，同时解包到 dist/dev/
```

只需要 Python 3.9 及以上（macOS 自带的就行）。在 Iris 的「设置 → 插件 → 发现 → 手动安装 → 本地安装包…」选 `dist/` 里的文件即可预览；需要 Iris v0.0.43 或更新版本。

调颜色时更快的办法（Iris v0.0.30 起）：在「设置 → 插件 → 发现」打开 **开发者模式**，点「开发目录…」选 `dist/dev/`，之后每次 `python3 pack.py` 再到插件详情页点「热重载」。

## 发版

1. 改 `plugin.json` 里的 `version`。
2. 打标签并推送：

   ```bash
   git tag v0.1.0 && git push origin v0.1.0
   ```

3. `release.yml` 会校验标签与版本一致、打包，并在 GitHub Releases 上传 `.irisplugin` 和 `SHA256SUMS`。

别人在 Iris 的「手动安装 → GitHub 仓库…」输入 `你的用户名/仓库名` 就能安装，之后自动更新。

## 进入社区目录

仓库留在你自己的账号下，给 [iris-plugins/.github](https://github.com/iris-plugins/.github) 的 `registry.json` 提一个 PR 即可（`kind` 写 `theme`，`permissions_hint` 写 `["ui_theme"]`），详见 [贡献指南](https://github.com/iris-plugins/.github/blob/main/CONTRIBUTING.md)。

做好了欢迎到 [讨论区](https://github.com/iris-plugins/.github/discussions) 发截图。

---

## English

A starting point for an [Iris](https://github.com/Alpenl/iris) theme. Themes are declarative: one `plugin.json`, no code. Click **Use this template** to create a repository in your own account.

1. **Rename**: `id`, `name`, `description`, `author` and `theme.name` in `plugin.json` (use `<you>.<name>`, never `iris.*`), and the copyright line in `LICENSE-MIT`. The release workflow refuses to publish while the id is still `yourname.*`.
2. **Edit** the colours, corner radius, row height and other keys under `theme` (see the [theme reference](https://iris-plugins.github.io/iris-website/en/reference/theme/) and [Slate](https://github.com/iris-plugins/iris-plugin-slate)), run `python3 pack.py` (Python 3.9+), and install `dist/*.irisplugin` via *Settings → Plugins → Discover → Manual install → Local package…* (Iris v0.0.43+). With Iris v0.0.30+ you can instead turn on *Developer Mode* there, pick `dist/dev/` with *Dev Folder…*, and press *Hot Reload* after each `python3 pack.py`.
3. **Release**: bump `version`, push a `v<version>` tag; the workflow packs and uploads the release. Users install with `you/repo` and get updates automatically.
4. **Community directory**: open a PR against `registry.json` in [iris-plugins/.github](https://github.com/iris-plugins/.github) (`kind: "theme"`, `permissions_hint: ["ui_theme"]`).

Questions and screenshots welcome in [Discussions](https://github.com/iris-plugins/.github/discussions).
