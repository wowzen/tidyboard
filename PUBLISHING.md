# Publishing Checklist

This folder is the public GitHub distribution repository content.

Do not push the project source directory to a public GitHub repository if source-code protection is required.

## Recommended GitHub Setup

Repository type:

- Public repository for binary distribution only.
- Suggested name: `macfences` or `macfences-release`.
- Do not add source files such as `main.js`, `preload.js`, `helper/main.swift`, `package.json`, or `node_modules`.

Release type:

- Tag: `v0.1.0-alpha.1`
- Title: `MacFences v0.1.0-alpha.1`
- Mark as pre-release.
- Upload asset: `dist/MacFences-1.0.0-arm64-mac.zip`

## Local Commands

Run these commands from the source project root:

```bash
cd /Users/zy/Documents/codex/projects/macfences/release-github
git init
git add README.md PRIVACY.md LICENSE.md RELEASE_NOTES.md SHA256SUMS.txt .gitignore PUBLISHING.md
git commit -m "docs: prepare MacFences binary distribution repository"
```

Create a new public GitHub repository manually in the GitHub web UI, then run:

```bash
git branch -M main
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/macfences-release.git
git push -u origin main
```

Then create a GitHub Release:

```bash
gh release create v0.1.0-alpha.1 \
  /Users/zy/Documents/codex/projects/macfences/dist/MacFences-1.0.0-arm64-mac.zip \
  --repo YOUR_GITHUB_USERNAME/macfences-release \
  --title "MacFences v0.1.0-alpha.1" \
  --notes-file RELEASE_NOTES.md \
  --prerelease
```

If `gh` is not installed, create the release in the GitHub web UI and upload:

```text
/Users/zy/Documents/codex/projects/macfences/dist/MacFences-1.0.0-arm64-mac.zip
```

## Source Protection Rules

Before pushing, verify the release repository contains only:

```text
.gitignore
LICENSE.md
PRIVACY.md
PUBLISHING.md
README.md
RELEASE_NOTES.md
SHA256SUMS.txt
```

Never push:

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

