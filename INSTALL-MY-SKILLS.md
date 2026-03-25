# 安装自定义 Skills

## 目的

这份说明用于把下面这 3 个 skill 通过官方 `Skill Installer` 方式安装：

- `agency-router`
- `agency-ppt-builder`
- `dongjiyong-workstyle`

## 为什么要这样做

当前看起来，Codex 的 UI skill 列表更稳定识别：

- 系统内置 skill
- 官方安装器安装的 skill

而不一定稳定识别“手工直接放进 `~/.codex/skills` 目录”的 skill。

所以这份 repo 的目标是：

`先推到 GitHub，再用 Skill Installer 安装。`

## 当前 repo 结构

```text
codex-skills-repo/
  skills/
    agency-router/
    agency-ppt-builder/
    dongjiyong-workstyle/
```

## 使用步骤

### 第一步：推到 GitHub

把这个目录推到你自己的 GitHub 仓库，例如：

`dongjiyong/codex-skills`

## 第二步：用 Skill Installer 安装

安装 `agency-router`：

```text
[$skill-installer](C:/Users/dongjiyong/.codex/skills/.system/skill-installer/SKILL.md) install from GitHub repo dongjiyong/codex-skills path skills/agency-router
```

安装 `agency-ppt-builder`：

```text
[$skill-installer](C:/Users/dongjiyong/.codex/skills/.system/skill-installer/SKILL.md) install from GitHub repo dongjiyong/codex-skills path skills/agency-ppt-builder
```

安装 `dongjiyong-workstyle`：

```text
[$skill-installer](C:/Users/dongjiyong/.codex/skills/.system/skill-installer/SKILL.md) install from GitHub repo dongjiyong/codex-skills path skills/dongjiyong-workstyle
```

## 更直接的命令思路

如果你在终端里直接运行安装脚本，命令形态会是：

```powershell
python C:\Users\dongjiyong\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo dongjiyong/codex-skills --path skills/agency-router
```

其他两个 skill 把 `--path` 换掉即可。

## 安装后

安装完成后：

1. 重启 Codex
2. 新开线程
3. 再看 UI skill 列表里是否出现这些 skill

## 预期结果

如果问题确实是“UI 不认手工本地 skill，只更稳定认官方安装来源”，那么通过这种方式安装后，列表显示概率会更高。
