---
name: herdr-update
description: Herdr（herdr-app）或 herdr-core 升级后的例行工作：查两边的版本和是否有新版，把上游内置 layout/mod 的改动合进本仓库里 clone 出来的副本并同步到本机 ~/.config/herdr-app，检查装在本机的外部 mod 有没有新版、展示改动并问用户要不要更新，最后给用户一份面向用户的更新总结。用户说「herdr 更新了 / herdr-app 更新了，看一下 / herdr-core 有没有更新 / 这次更新了啥 / 合一下上游改动 / 外部 mod 有没有更新」时使用。
---

# herdr-update

五步，按顺序做：查更新 → 合入上游改动并同步 → 自带 mod 的本地补丁 → 外部 mod → 给用户总结。

## 1. 查更新

**herdr-app**（自己下载更新，重启后生效）

- 当前版本：`herdr-app --version`
- 新版说明：`~/.config/herdr-app/update-notes-cache.md` 是远端 changelog 的缓存，最上面的版本号比当前版本新，说明有更新在等重启。
- 想立刻查一次：`herdr-app do app.check_updates`，结果在 Settings → Updates。不要自己执行 `app.update`（会重启 app），让用户决定。

**herdr-core**

- 本机正在跑的版本：`hc server status` 的 `version`。`holders` 里 `current: false` 的是旧 core 留下的托管进程，它们托管的终端是更新前开的。
- 其他机器：`hc machine ls` 的 `version`。
- 最新版本：`gh api repos/herdrdev/herdr-core/tags --jq '.[0].name'`
- 更新说明只在仓库的 `CHANGELOG.md` 里，GitHub Releases 是空的：
  `gh api repos/herdrdev/herdr-core/contents/CHANGELOG.md -H 'Accept: application/vnd.github.raw'`
- app 首次启动新版时会顺带把本机 core 升到同代最新版；远端机器不会，要用 `hc machine update <name>`，这一步先问用户。

## 2. 合入上游改动并同步到本机

本仓库的 clone 记录了来源：`grep -rn '"cloned_from"' --include='*.json' .`（mod 在 `mod.json`，layout 在 `layouts/*.json`）。上游的新版就是本机 `~/.config/herdr-app/mods/<name>/` 和 `~/.config/herdr-app/layouts/<name>.json`，app 升级时会覆盖它们。

对每个 clone：

1. 和上游新版做两方 diff：
   - mod：`diff ~/.config/herdr-app/mods/<上游名>/main.js <folder>/mods/<clone名>/main.js`，资源文件（svg 等）用 `cmp` 逐个比。
   - layout：`diff <(jq -S 'del(.cloned_from)' ~/.config/herdr-app/layouts/<上游名>.json) <(jq -S 'del(.cloned_from)' <folder>/layouts/<clone名>.json)`
2. 把每块差异分成「我们的改动」和「上游的改动」。我们改了什么写在各 folder 的 `RECIPE.md` 和 `README.md` 里，代码里也常带 `glab:` 之类的注释；拿不准时看 `git log -p -- <folder>`，再对照第 1 步的 app changelog 找对应条目。
3. 只把上游那部分搬进 clone，我们的改动保持不动。上游删掉的逻辑在 clone 里也删掉。搬完再 diff 一次，剩下的应该全是我们的改动。
4. 把 `cloned_from.version` 改成新版本号。版本号只记在这里，README 里不写版本号。
5. 同步并检查：
   ```sh
   ./sync.sh <folder>
   herdr-app check ~/.config/herdr-app/mods/<每个 mod>
   herdr-app status   # errors 应为空
   ```

上游 diff 没变化的 clone 也要更新 `cloned_from.version`，表示它已经和这个版本对过了。不提交，除非用户要求。

## 3. 自带 mod 的本地补丁

`patches/` 里文件名不在 `external-mods.json` 任何 `patch` 字段中的补丁，改的是 Herdr 自带的 mod：`patches/<name>.patch` 对应 `~/.config/herdr-app/mods/<name>/`。app 升级可能把这些文件换回原样。对每个：

1. `patch -p1 -R --dry-run -d ~/.config/herdr-app/mods/<name> < patches/<name>.patch` 能过，说明补丁还在，跳到第 3 步。
2. 否则 `patch -p1 -d ~/.config/herdr-app/mods/<name> < patches/<name>.patch` 重新打上。打不上就停下，把上游这个文件的新内容和补丁给用户看，商量怎么合，合完重新生成补丁（上游原文件和本机文件 `diff -u`，`a/`、`b/` 前缀）。
3. 按下面各补丁的说明确认功能还能用，`herdr-app check ~/.config/herdr-app/mods/<name>`。

**new-menu**（⌘T 弹出新建菜单，再按数字启动对应 agent；⇧⌘T 开普通终端）

- 补丁给 `mod.json` 加了 `overlay` 尺寸，让 `mod.open:new-menu` 弹出的菜单大小合适（不加时尺寸是默认值）。按键绑定在 `~/.config/herdr-app/keys.json`：`"cmd-t": "mod.open:new-menu"`、`"cmd-shift-t": "tab.new"`，keys.json 用户改过，升级不会覆盖。
- 高度要等于菜单内容高度：按上游 `main.js` 里 `render()` 根节点 `.h(...)` 的公式和本机 agent 数算出来，和补丁里的 `height` 比。公式变了或装了新 agent 就改补丁。宽度对照 tab 栏 + 按钮里 `openOverlay({ mod: "new-menu", ... width })`。
- 验证：`herdr-app do mod.open --name new-menu`，`herdr-app shot` 截图看菜单底部不空、不截断，再执行一次 `mod.open` 关掉。`herdr-app commands` 里 `mod.open` 还在、菜单 `on_key_down` 还支持数字键。

## 4. 外部 mod

外部 mod 是从别人仓库原样拷进 `~/.config/herdr-app/mods/` 的 mod，来源只记在本仓库的 `external-mods.json`：键是本机的 mod 名，`repo` 是 GitHub 的 `owner/name`，`path` 是仓库里的 mod 目录，`commit` 是本机那份拷自的提交，`patch`（可选）是本仓库里对它的本地改动，更新后要重新打上。跟踪的是仓库默认分支。

**分类。** 把 `~/.config/herdr-app/mods/` 下每个目录归到一类：

- Herdr 自带：`~/.config/herdr-app/installed.json` 的键（`layout:` 开头的除外）。
- 本仓库：`*/mods/*` 下有同名目录。
- 外部：`external-mods.json` 里有。
- 都不是：来源不明。列给用户，问来源；用户给了就补进 `external-mods.json`（`commit` 取和本机那份 `diff -r` 一致的提交），给不了就只报告。

**查更新。** 对每个外部 mod，把它的仓库 clone 到 scratchpad（同一仓库只 clone 一次，`git clone --filter=blob:none`），然后：

1. 本机改动：`git -C <clone> archive <commit> <path>` 解到临时目录，和本机 `mods/<name>/` 做 `diff -r -x jsconfig.json -x '*.d.ts' -x .cache`（这几个是 Herdr 往每个 mod 目录里写的，和 `sync.sh` 排除的一样）。有 `patch` 的，先在临时目录里 `patch -p1` 打上再比。还有差异说明本机被改过且不在补丁里，更新会覆盖掉，要在展示时写明。
2. 上游改动：`git log --format='%h %ad %s' --date=short <commit>..HEAD -- <path>`。没有提交就是最新，下面跳过。
3. 读 `git diff <commit> HEAD -- <path>`，连同仓库里这个 mod 的说明文档（README、RECIPE 或 docs 下对应的页）一起看懂改了什么。另外查一下仓库里这个 mod 旁边的 `keys.json` 有没有变化。

**展示。** 每个有更新的 mod 一节：

- 提交数和日期范围。
- 用户能感觉到的变化，一句一条；零碎修复合成一句。
- 新增的风险点单独列：第一次出现的联网（`fetch`、`http`）、新的 `exec` 命令、读写 mod 目录以外的文件。
- 本机改动会被覆盖的，写明。
- 新增或改动的快捷键。

**询问。** 用 AskUserQuestion 让用户勾选要更新的 mod（multiSelect）。不问就不更新。

**更新**选中的每个：

```sh
rsync -a --delete --exclude jsconfig.json --exclude '*.d.ts' --exclude .cache <clone>/<path>/ ~/.config/herdr-app/mods/<name>/
patch -p1 -d ~/.config/herdr-app/mods/<name> < <patch>   # 有 patch 的
herdr-app check ~/.config/herdr-app/mods/<name>
```

补丁打不上（有 `.rej`）就停下，把冲突的那几处和上游改动一起给用户看，商量怎么合，合完重新生成补丁：上游 `HEAD` 的 mod 目录和本机目录 `diff -ru`，文件名用 `a/`、`b/` 前缀，只含补丁本来就改的那几个文件。

把 `external-mods.json` 里它的 `commit` 改成 clone 的 `HEAD`。快捷键有变化的，合进 `~/.config/herdr-app/keys.json` 和引用它的 folder 的 `keys.json`，覆盖已占用的键先问。最后 `herdr-app status` 的 `errors` 应为空。

## 5. 给用户总结

用中文，在对话里直接给，先结论后细节：

- **版本**：app 和 core 各自从哪个版本到哪个版本，远端机器各在哪个版本。
- **用户能感觉到的变化**：从 app changelog（`update-notes-cache.md` 里旧版本到新版本之间的各节）和 core 的 `CHANGELOG.md` 里挑，重要的放前面（带粗体标题的 New 条目、影响终端存活或日常操作的修复），零碎修复合成一句。和本仓库 mod 相关的 mod API 变化单独点出来，说明用没用上。
- **本仓库合了什么**：每个 clone 合入了哪些上游改动，一句话一条，带上游的 issue 号。
- **自带 mod 的本地补丁**：哪些还在、哪些重新打上或改过。
- **外部 mod**：更新了哪些、跳过了哪些，有没有来源不明的 mod。
- **建议用户做的事**：比如远端机器升 core、旧终端关掉重开（看 `holders` 里 `current: false` 的），只列这次确实需要的。
