# shanghai-barbarian · Cursor Skill

面向 AI 助手的本地 Skill：帮助回答与上海 **BARBARIAN（野蛮人）**相关的体验向问题（氛围、点单思路、门店检索线索等）。**不包含**官方实时菜单、排队或 MCP；涉及营业状态、价格、活动请以大众点评 / 美团 / 门店为准。

核心文件为仓库根目录下的 [`SKILL.md`](./SKILL.md)。

## 安装方式

### 方式一：Git 克隆（推荐）

在本机任选目录执行（将 Skill 安装为**个人全局**技能，所有项目可用）：

```bash
mkdir -p ~/.cursor/skills
git clone git@github.com:HanochZhu/shanghai-barbarian.git ~/.cursor/skills/shanghai-barbarian
```

若尚未配置 SSH，可使用 HTTPS：

```bash
git clone https://github.com/HanochZhu/shanghai-barbarian.git ~/.cursor/skills/shanghai-barbarian
```

**仅当前项目使用**时，克隆到项目内：

```bash
git clone git@github.com:HanochZhu/shanghai-barbarian.git .cursor/skills/shanghai-barbarian
```

### 方式二：手动下载

从 GitHub 下载本仓库 ZIP，解压后确保目录中包含 `SKILL.md`，再将整个文件夹放到：

| 用途 | 路径 |
|------|------|
| 个人全局 | `~/.cursor/skills/shanghai-barbarian/` |
| 仅当前仓库 | `<你的项目>/.cursor/skills/shanghai-barbarian/` |

### 安装后

重启 Cursor，或新开一个 Agent 对话。只要 `SKILL.md` 位于上述目录之一，Cursor 会在合适场景加载该 Skill。

## 验证

确认文件存在：

```bash
test -f ~/.cursor/skills/shanghai-barbarian/SKILL.md && echo "OK" || echo "缺少 SKILL.md"
```

## 维护者：推送到本仓库

首次将本地目录与远程关联并推送（在 Skill 目录内执行）：

```bash
cd ~/.cursor/skills/shanghai-barbarian
git init
git remote add origin git@github.com:HanochZhu/shanghai-barbarian.git
git add SKILL.md README.md
git commit -m "Add shanghai-barbarian Cursor skill"
git branch -M main
git push -u origin main
```

若远程已有提交，请先 `git pull origin main --rebase` 再推送。

## 仓库地址

- SSH：`git@github.com:HanochZhu/shanghai-barbarian.git`
- HTTPS：`https://github.com/HanochZhu/shanghai-barbarian.git`

## 许可

以仓库内 `LICENSE` 为准（若未添加，默认由维护者自行决定）。
