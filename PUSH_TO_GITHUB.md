# 推送到 GitHub 指南

## 前提条件

需要配置 GitHub 认证，有两种方式：

### 方式 1: SSH Key（推荐）

```bash
# 生成 SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# 添加到 GitHub
cat ~/.ssh/id_ed25519.pub
# 复制输出内容到 GitHub: Settings → SSH and GPG keys → New SSH key

# 测试连接
ssh -T git@github.com
```

### 方式 2: Personal Access Token

```bash
# 在 GitHub 生成 Token:
# Settings → Developer settings → Personal access tokens → Tokens (classic)
# Scopes: repo (完整控制私有仓库)

# 使用 Token 推送
git remote set-url origin https://<TOKEN>@github.com/timesky/pytest-adaptive-planner.git
git push -u origin main
```

## 推送步骤

当前技能目录已初始化为独立 git 仓库：

```bash
cd /home/develop/workspace/flight/fare-test-20260408-pytest/docs/superpowers/skills/pytest-adaptive-planner

# 1. 配置远程仓库（二选一）

# SSH 方式（推荐）
git remote set-url origin git@github.com:timesky/pytest-adaptive-planner.git

# HTTPS + Token 方式
git remote set-url origin https://<TOKEN>@github.com/timesky/pytest-adaptive-planner.git

# 2. 推送
git push -u origin main

# 3. 验证
git remote -v
git log --oneline
```

## 后续更新流程

```bash
# 在 fare-test-20260408-pytest 项目中修改技能文件后：
cd /home/develop/workspace/flight/fare-test-20260408-pytest/docs/superpowers/skills/pytest-adaptive-planner

git add .
git commit -m "描述改动"
git push
```

## 文件结构

```
pytest-adaptive-planner/
├── README.md           # 技能使用文档
├── SKILL.md            # 技能定义（Claude Code 加载）
├── implementation_log.md  # 实施经验记录
├── .gitignore          # Git 忽略规则
└── PUSH_TO_GITHUB.md   # 本文件
```

## 注意事项

1. **单元测试不应修改系统软件版本** - 环境配置应在 `.env.test` 中独立管理
2. **技能文件保持精简** - 仅包含核心逻辑和文档
3. **版本更新** - 修改 `README.md` 和 `SKILL.md` 中的版本号
