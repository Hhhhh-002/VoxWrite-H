# Git 工业级使用流程指南

> 适用于 VoxWrite-H 项目的标准 Git 工作流

---

## 📋 日常开发三连（最常用）

```bash
# 1️⃣ 查看当前状态（养成习惯）
git status

# 2️⃣ 添加改动到暂存区
git add .

# 3️⃣ 提交到本地仓库
git commit -m "feat: 添加XX功能"

# 4️⃣ 推送到 GitHub
git push
```

---

## 🏭 工业级 Git 工作流清单

### 一、开发前准备

```bash
# 1. 拉取最新代码（确保基于最新版本开发）
git pull

# 2. 创建功能分支（不要直接在 main 上改！）
git checkout -b feature/xxx功能名称
# 或
git checkout -b fix/xxx修复问题
```

### 二、日常开发循环

```bash
# 1. 查看当前修改状态
git status

# 2. 查看具体改了哪些内容
git diff

# 3. 添加文件到暂存区（按功能分批次）
git add src/main/java/xxx.java          # 只添加某个文件
git add src/main/java/com/xxx/          # 添加某个目录
git add -p                              # 交互式添加（精准控制）

# 4. 提交代码（写清晰的提交信息）
git commit -m "类型: 简短描述"

# 可选：如果发现漏了文件，可以补提交
git add 忘记的文件.java
git commit --amend --no-edit
```

### 三、提交信息规范

```
<类型>: <简短描述>

<详细说明（可选）>
```

| 类型 | 说明 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat: 添加 Vosk 离线语音识别引擎` |
| `fix` | 修复 Bug | `fix: 修复麦克风权限检测失败问题` |
| `refactor` | 重构代码 | `refactor: 重构音频采集模块接口` |
| `docs` | 文档更新 | `docs: 更新 README 构建说明` |
| `style` | 代码格式 | `style: 调整缩进和空格` |
| `test` | 测试相关 | `test: 添加 ASRController 单元测试` |
| `chore` | 构建/工具 | `chore: 更新 Maven 依赖版本` |

### 四、功能开发完成 → 合并到主分支

```bash
# 1. 先提交当前分支的所有改动
git add .
git commit -m "feat: 完成XX功能开发"

# 2. 切回 main 分支并拉取最新代码
git checkout main
git pull

# 3. 切回功能分支，将 main 合并进来（解决可能的冲突）
git checkout feature/xxx
git merge main

# 4. 如果有冲突，手动解决后：
git add .                    # 添加解决冲突后的文件
git commit -m "fix: 解决与 main 的合并冲突"

# 5. 切换到 main 合并功能分支
git checkout main
git merge feature/xxx

# 6. 推送 main 到 GitHub
git push

# 7. 删除本地功能分支（清理）
git branch -d feature/xxx
```

### 五、紧急修复 Bug 流程

```bash
# 1. 从 main 创建修复分支
git checkout main
git checkout -b fix/紧急问题描述

# 2. 修复代码并提交
git add .
git commit -m "fix: 修复XX紧急问题"

# 3. 合并到 main 并推送
git checkout main
git merge fix/紧急问题描述
git push

# 4. 删除修复分支
git branch -d fix/紧急问题描述
```

### 六、常用辅助命令

```bash
# 查看提交历史
git log --oneline --graph           # 简洁图形化历史
git log --oneline -5                # 最近5条提交

# 撤销操作
git restore 文件名.java              # 撤销工作区修改
git restore --staged 文件名.java     # 撤销暂存区（保留修改）
git reset --soft HEAD~1             # 撤销上次提交（保留修改）
git reset --hard HEAD~1             # 彻底回退到上一个版本（慎用！）

# 暂存当前工作（临时切分支时用）
git stash                           # 暂存当前修改
git stash pop                       # 恢复暂存的修改

# 查看分支
git branch                          # 本地分支列表
git branch -a                       # 所有分支（含远程）
```

### 七、多人协作补充

```bash
# 推送新分支到远程
git push -u origin feature/xxx

# 删除远程分支
git push origin --delete feature/xxx

# 拉取远程新分支
git fetch
git checkout -b feature/xxx origin/feature/xxx
```

---

## ⚠️ 常见问题与避坑指南

| 场景 | 错误做法 ❌ | 正确做法 ✅ |
|------|------------|------------|
| 提交信息 | `git commit -m "改了点代码"` | `git commit -m "feat: 添加VAD端点检测"` |
| 直接在 main 改 | 在 main 分支直接开发 | 创建 feature 分支开发 |
| 提交前不拉取 | 直接 push 被拒绝 | 先 `git pull` 再 `git push` |
| 一次提交太多 | `git add .` → 全量提交 | 按功能分批次 add 提交 |
| 忘记拉取最新代码 | 基于旧代码开发 → 冲突不断 | 开始前先 `git pull` |
| 提交后发现漏文件 | 手足无措 | `git commit --amend` 补提交 |

---

> 💡 **黄金法则**：
> 1. **小步提交** — 每个提交只做一件事，方便回滚
> 2. **写清消息** — 让别人（包括未来的你）看懂
> 3. **勤拉代码** — 避免积压大量冲突
> 4. **不要直接改 main** — 永远用功能分支
