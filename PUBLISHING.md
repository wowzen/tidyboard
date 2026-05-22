# TidyBoard GitHub 发布指引

这个目录是 **TidyBoard 的公开 GitHub 发布仓库内容**。

请注意：如果要保护源代码，不要把 `/Users/zy/Documents/codex/projects/macfences` 这个源码工程目录直接推送到公开 GitHub 仓库。公开仓库只放本目录里的发布文档和 GitHub Release 安装包。

## 一、推荐仓库形式

建议创建一个公开仓库，只用于二进制安装包分发。

推荐仓库名：

```text
tidyboard
```

如果 `tidyboard` 已被占用，可以使用：

```text
tidyboard-release
tidyboard-mac
```

仓库只应该包含：

```text
.gitignore
LICENSE.md
PRIVACY.md
PUBLISHING.md
README.md
RELEASE_NOTES.md
SHA256SUMS.txt
```

不要放入源码文件，例如：

```text
main.js
preload.js
renderer.js
preferences.js
helper/
package.json
package-lock.json
node_modules/
dist/mac-arm64/
```

## 二、推荐 Release 信息

建议首个版本按 Alpha 测试版发布。

```text
Tag: v0.1.0-alpha.1
标题: TidyBoard v0.1.0-alpha.1
类型: Pre-release / 预发布版
安装包: TidyBoard-1.0.0-arm64-mac.zip
```

说明口径：

```text
这是 TidyBoard 的首个 Alpha 测试版本，适合 Apple Silicon Mac 用户试用。
当前安装包尚未完成 Apple Developer ID 签名和公证，首次打开时可能出现 macOS 安全提示。
```

## 三、在 GitHub 网页上创建仓库

1. 打开 GitHub。
2. 点击右上角 `+`，选择 `New repository`。
3. 仓库名填写 `tidyboard` 或 `tidyboard-release`。
4. Visibility 选择 `Public`。
5. 不要勾选 `Add a README file`。
6. 不要添加 `.gitignore`。
7. 不要选择开源 License。
8. 点击 `Create repository`。

## 四、推送发布仓库文档

在终端中执行：

```bash
cd /Users/zy/Documents/codex/projects/macfences/release-github
git branch -M main
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/tidyboard.git
git push -u origin main
```

把 `YOUR_GITHUB_USERNAME` 替换成你的 GitHub 用户名。

如果你的仓库名不是 `tidyboard`，也要同步替换命令最后的仓库名。

## 五、创建 GitHub Release

如果本机安装并登录了 GitHub CLI，可以执行：

```bash
cd /Users/zy/Documents/codex/projects/macfences/release-github
gh release create v0.1.0-alpha.1 \
  /Users/zy/Documents/codex/projects/macfences/dist/TidyBoard-1.0.0-arm64-mac.zip \
  --repo YOUR_GITHUB_USERNAME/tidyboard \
  --title "TidyBoard v0.1.0-alpha.1" \
  --notes-file RELEASE_NOTES.md \
  --prerelease
```

如果没有安装 `gh`，可以在 GitHub 网页上操作：

1. 进入刚创建的 GitHub 仓库。
2. 点击右侧或顶部的 `Releases`。
3. 点击 `Draft a new release`。
4. Tag 填写 `v0.1.0-alpha.1`。
5. Release title 填写 `TidyBoard v0.1.0-alpha.1`。
6. 勾选 `Set as a pre-release`。
7. 将下面这个文件拖进去上传：

```text
/Users/zy/Documents/codex/projects/macfences/dist/TidyBoard-1.0.0-arm64-mac.zip
```

8. Release notes 可以复制 `RELEASE_NOTES.md` 的内容。
9. 点击 `Publish release`。

## 六、发布前最后检查

发布前执行：

```bash
cd /Users/zy/Documents/codex/projects/macfences/release-github
find . -maxdepth 2 -type f | sort
```

确认输出里没有源码文件。

再执行：

```bash
shasum -a 256 /Users/zy/Documents/codex/projects/macfences/dist/TidyBoard-1.0.0-arm64-mac.zip
cat SHA256SUMS.txt
```

确认两个 SHA256 值一致。

## 七、源码保护原则

当前建议采用“双仓库”策略：

```text
私有源码仓库：保存完整工程代码，仅自己或协作者可见。
公开发布仓库：只放说明文档和 GitHub Release 安装包。
```

这样用户可以下载和反馈问题，但无法直接看到源码。

