# Kiki 人才库

[Kiki](https://github.com/lkyxuan/kiki) 的人才库：**https://lkyxuan.github.io/kiki-store/**

网站就是这个仓库里的 `index.html`，读 `store.json` 列出每位协调者。点「在 Kiki 里打开」会拉起 Kiki（`kiki://install?...`），先看清它会做什么，确认后才装上。

现在只上架协调者（`"type": "agent"`）：一个文件夹，里面有 `AGENTS.md` 和 `skills/`。外观不再从这里装。

## 上架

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
  "repo": "你的账号/你的仓库",
  "path": "仓库里的子文件夹，放在根目录就不写",
  "ref": "40 位 commit SHA",
  "preview": "preview.png"
}
```

- `ref`：必须是**完整的 commit SHA**，不能写分支名。Kiki 装的永远是审核过的这一版，作者之后改仓库不会悄悄影响别人。要发新版，提 PR 改 `ref`。
- `preview`：缩略图，约 192×124，路径相对 `path`；可以不写。

### 审核看什么

说明里写清楚它负责什么、会联系哪些网站；没有可疑的命令或要密钥的地方。

## 讨论

想法、求助、晒作品，去 [Discussions](../../discussions)。
