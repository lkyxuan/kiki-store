# Kiki 商店

[Kiki](https://github.com/lkyxuan/kiki) 的商店：**https://lkyxuan.github.io/kiki-store/**

网站就是这个仓库里的 `index.html`，读 `store.json` 列出工具和协调者。点「安装」或「在 Kiki 里打开」会直接跳到 Kiki（`kiki://install?...`），先看清它会做什么，确认后才装上，不用自己下载。

上架三类：

- **工具**（`"type": "tool"`）：装在你电脑上的程序，比如苹果日历。只放 Kiki 审过源码的那一版。
- **Mac 应用**（`"type": "app"`）：Kiki 自己做的、单独下载的程序，比如 AI 搬家。点「下载」直接下，不用装 Kiki。`url` 只认 `dl.kikibao.com/latest/` 下的文件，`about` 只认 `kikibao.com` 的页面。
- **协调者**（`"type": "agent"`）：一个文件夹，里面有 `AGENTS.md` 和 `skills/`。

外观不再从这里装。

网页有英文和中文，默认英文，右上角切换，选过会记住。要直接给人中文页，发 `?lang=zh` 的链接。

## 上架协调者

1. 把你的协调者放在一个**公开**的 GitHub 仓库（可以是仓库里的一个文件夹）。
2. Fork 这个仓库，在 `store.json` 的 `items` 里加一条，提 PR。
3. 审核通过合并后，网站上就能看到。

```json
{
  "id": "my-agent",
  "type": "agent",
  "name": "名字",
  "author": "你的名字",
  "description": "一句话介绍（160 字以内）",
  "en": { "name": "English name", "description": "One-sentence description in English" },
  "repo": "你的账号/你的仓库",
  "path": "仓库里的子文件夹，放在根目录就不写",
  "ref": "40 位 commit SHA",
  "preview": "preview.png"
}
```

- `en`：英文页上显示的字，名字和介绍都要写；没写的那项会显示中文。工具的 `prepare`、`reads`、`writes`、`prep`、`perm`、`size`、`system`、`requires`、`net` 也写一份英文放在这里。仓库、版本这些写在 `en` 里不算数。
- `ref`：必须是**完整的 commit SHA**，不能写分支名。Kiki 装的永远是审核过的这一版，作者之后改仓库不会悄悄影响别人。要发新版，提 PR 改 `ref`。
- `preview`：缩略图，约 192×124，路径相对 `path`；可以不写。

### 审核看什么

说明里写清楚它负责什么、会联系哪些网站；没有可疑的命令或要密钥的地方。

## 工具怎么上架

工具由 Kiki 这边审过再上架，不收 PR 直接加；想要哪个，去 [Issues](../../issues) 提。

- 链接只带名字（`kiki://install?type=tool&id=calendar`）。装什么、哪个版本、文件的校验和都写在 Kiki 自己的程序里，这里的 `version`、`size` 只是给人看的说明，改了也装不到别的东西。
- 上架顺序：先发带这个工具的 Kiki，再在 `store.json` 加一条，不然旧版 Kiki 会提示没有这个工具。
- 换版本时，这里的 `version`、`source`、`reviewed` 跟 Kiki 里锁定的一起改。

## 讨论

想法、求助、晒作品，去 [Issues](../../issues)。
