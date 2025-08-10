# PyCharm中Git操作完整指南

## 1. Git基础操作

### 提取(Fetch) vs 拉取(Pull)

**提取 (Fetch)**
- 作用：从远程仓库下载最新的提交记录到本地，但不会自动合并到当前分支
- 安全性：相对安全，不会改变你当前的工作状态
- 结果：更新本地的远程分支引用（如origin/main），让你看到远程仓库的最新状态
- 适用场景：想查看远程仓库有什么更新，但暂时不想合并到本地分支

**拉取 (Pull)**
- 作用：相当于先执行Fetch，然后自动将远程分支的更改合并到当前本地分支
- 本质：Pull = Fetch + Merge（或Rebase，取决于配置）
- 风险：可能产生合并冲突，会直接改变当前分支的代码
- 适用场景：确定要将远程更改同步到本地分支

**在PyCharm中的操作**
- Fetch：VCS → Git → Fetch
- Pull：VCS → Git → Pull 或者工具栏的拉取按钮

**建议的工作流程**
1. 先用Fetch查看远程更新
2. 检查更改内容是否合适
3. 再用Pull将更改合并到本地

## 2. 常见问题解决

### 问题1：main 没有跟着的分支

**问题原因**
- 本地分支 `main` 没有设置upstream（上游分支）
- 通常发生在新建仓库或者分支重命名后

**解决方法**

**方法1：在PyCharm中设置**
1. 右键点击 `main` 分支
2. 选择 "Set Tracked Branch"（设置跟踪分支）
3. 选择 `origin/main` 作为上游分支

**方法2：使用命令行**
```bash
git branch --set-upstream-to=origin/main main
```

**方法3：推送时设置**
```bash
git push -u origin main
```

### 问题2：fatal: no commit on branch 'main' yet

**问题原因**
- 本地 `main` 分支是新创建的，还没有进行过任何提交
- 无法为空分支设置upstream

**解决步骤**

**1. 先进行一次提交**
在PyCharm中：
1. 创建或修改一个文件（比如README.md）
2. 将文件添加到暂存区：VCS → Git → Add
3. 提交更改：VCS → Commit（Ctrl+K）

或使用命令行：
```bash
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"
```

**2. 推送并设置upstream**
```bash
git push -u origin main
```

### 问题3：推送被拒绝

**常见原因**
- 远程仓库已经有内容，而你的本地提交历史与远程不匹配
- 远程仓库在创建时自动生成了README、LICENSE等文件

**解决方法**

**方法1：先拉取远程内容（推荐）**
```bash
git pull origin main --allow-unrelated-histories
```

**方法2：在PyCharm中操作**
1. VCS → Git → Pull
2. 在弹出的对话框中勾选 "Allow unrelated histories"
3. 点击Pull
4. 如有冲突，按提示解决
5. 解决后再推送

### 问题4：合并时的文件冲突

**错误示例**
```
error: The following untracked working tree files would be overwritten by merge:
        .idea/inspectionProfiles/profiles_settings.xml
        .idea/modules.xml
Please move or remove them before you merge.
```

**解决方法**

**删除冲突文件**
```bash
rm .idea/inspectionProfiles/profiles_settings.xml
rm .idea/modules.xml
git pull origin main --allow-unrelated-histories
```

**处理.idea目录（推荐）**
```bash
# 删除整个.idea目录
rm -rf .idea/
# 执行合并
git pull origin main --allow-unrelated-histories
# 将.idea添加到.gitignore
echo ".idea/" >> .gitignore
git add .gitignore
git commit -m "Add .gitignore for .idea directory"
git push origin main
```

## 3. 分支管理

### 创建新分支

**方法1：使用PyCharm界面（推荐）**
1. 在PyCharm右下角点击当前分支名称
2. 在弹出的菜单中选择 "New Branch"
3. 输入分支名称：如 `feature_1`
4. 确保勾选 "Checkout branch"（切换到新分支）
5. 点击 "Create"

**方法2：使用Git菜单**
1. VCS → Git → Branches
2. 点击 "New Branch"
3. 输入分支名称
4. 点击 "Create"

**方法3：使用终端**
```bash
# 创建并切换到新分支
git checkout -b feature_1
```

### Pull Request工作流程

1. 在feature分支上开发完成
2. 推送分支到远程：`git push -u origin feature_1`
3. 在远程仓库网站创建Pull Request
4. 代码审查通过后合并
5. 清理本地分支

**PR完成后的清理**
```bash
# 切换回main分支
git checkout main
# 拉取最新的main
git pull origin main
# 删除本地feature分支
git branch -d feature_1
# 删除远程feature分支（如果需要）
git push origin --delete feature_1
```

## 4. 版本回退和修复

### 发现bug后的处理方式

**方式1：创建新分支修复bug（推荐）**
```bash
git checkout -b bugfix_feature_1
# 修复bug后提交
git add .
git commit -m "Fix bug in feature_1"
git push -u origin bugfix_feature_1
```

**方式2：直接在main上hotfix（简单bug）**
```bash
git checkout main
# 修复bug并提交
git add .
git commit -m "Hotfix: fix bug in feature_1"
git push origin main
```

**方式3：撤销合并（慎用）**
```bash
# 查看提交历史
git log --oneline
# 撤销合并提交
git revert -m 1 <merge_commit_hash>
git push origin main
```

### Git编辑器退出方法

当执行`git revert`等命令时，可能会打开编辑器：

**如果是vim编辑器**
1. 按 `Esc` 键（确保退出编辑模式）
2. 输入 `:wq` 然后按 `Enter`（保存并退出）

**如果是nano编辑器**
- 按 `Ctrl + X` 退出
- 如果提示保存，按 `Y` 确认，然后按 `Enter`

## 5. 高级分支管理策略

### 推荐策略：简化的Git Flow

**主要分支结构**
```
main (生产稳定版)
├── develop (开发主线)  
├── feature/user-login (功能分支)
├── feature/payment-system (功能分支)
├── hotfix/critical-bug (紧急修复)
└── release/v1.2.0 (版本发布)
```

**分支类型和命名规范**

1. **主分支**
   - `main`: 稳定的生产版本，随时可部署
   - `develop`: 开发主线，集成各种功能

2. **功能分支**（从develop分出）
   ```
   feature/user-authentication
   feature/data-visualization  
   feature/api-integration
   ```

3. **版本分支**（从develop分出）
   ```
   release/v1.0.0
   release/v2.1.0
   ```

4. **修复分支**（从main分出）
   ```
   hotfix/security-patch
   hotfix/critical-crash
   ```

### 开发工作流程

**开发新功能**
```bash
# 从develop创建功能分支
git checkout develop
git pull origin develop
git checkout -b feature/new-dashboard

# 开发完成后合并回develop
git checkout develop
git merge feature/new-dashboard
git push origin develop
git branch -d feature/new-dashboard
```

**准备发布版本**
```bash
# 从develop创建版本分支
git checkout develop
git checkout -b release/v1.2.0

# 在release分支做最后调试、文档更新
# 完成后合并到main和develop
git checkout main
git merge release/v1.2.0
git tag v1.2.0
git push origin main --tags

git checkout develop  
git merge release/v1.2.0
git push origin develop
```

**紧急修复**
```bash
# 从main创建hotfix分支
git checkout main
git checkout -b hotfix/critical-fix

# 修复完成后合并到main和develop
git checkout main
git merge hotfix/critical-fix
git tag v1.2.1
git push origin main --tags

git checkout develop
git merge hotfix/critical-fix
git push origin develop
```

## 6. 多功能并行开发

### 场景：两个功能分支同时开发

当第一个功能合并到develop后，第二个功能分支需要同步：

**方式1：Rebase（推荐）**
```bash
# 切换到feature/data-visualization分支
git checkout feature/data-visualization
# 拉取最新的develop
git fetch origin develop
# rebase到最新的develop
git rebase origin/develop
```

**优点**
- 保持线性的提交历史
- 看起来像是基于最新develop开发的
- 历史记录更清晰

**方式2：Merge**
```bash
# 在feature/data-visualization分支
git checkout feature/data-visualization
# 合并最新的develop
git merge origin/develop
```

**优点**
- 操作简单
- 保留真实的开发历史
- 不会改变已有提交

### 在PyCharm中操作

**Rebase方式**
1. 切换到目标功能分支
2. VCS → Git → Rebase...
3. 选择 `origin/develop` 作为目标
4. 点击 Rebase

**Merge方式**
1. 在功能分支
2. VCS → Git → Merge...  
3. 选择 `origin/develop`
4. 点击 Merge

## 7. 版本发布管理

### develop合并到main的时机

**1. 版本发布准备就绪**
```bash
git checkout main
git merge develop
git tag v1.1.0
git push origin main --tags
```

**2. 通过Release分支（推荐）**
```bash
# 从develop创建release分支
git checkout develop
git checkout -b release/v1.1.0

# 测试通过后合并到main
git checkout main
git merge release/v1.1.0
git tag v1.1.0

# 同时合并回develop
git checkout develop  
git merge release/v1.1.0
```

### 发布策略

**策略1：定期发布**
- 每两周或每月发布一次
- 时间驱动的发布节奏

**策略2：功能驱动发布**
- 当重要功能完成时发布
- 功能完成度驱动的发布

**策略3：里程碑发布**
- 达到特定目标时发布
- 项目阶段性目标驱动

### 版本管理

**语义化版本号**
- `v1.0.0`: 主版本.次版本.修订版本
- 主版本号：不兼容的API修改
- 次版本号：向下兼容的功能新增  
- 修订版本：向下兼容的bug修复

**标签管理**
```bash
# 创建版本标签
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin --tags

# 查看所有版本
git tag -l
```

## 8. .gitignore配置

### 设置IDE文件不被跟踪

**创建.gitignore文件**
在项目根目录创建`.gitignore`文件，内容包括：
```
.idea/
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
env/
venv/
.venv/
```

**在PyCharm中操作**
1. 右键项目根目录 → New → File
2. 文件名输入：`.gitignore`
3. 添加需要忽略的文件和目录

**使用PyCharm的忽略功能**
1. 右键需要忽略的文件/目录
2. 选择 Git → Add to .gitignore
3. 选择 Add to .gitignore

**提交.gitignore文件**
```bash
git add .gitignore
git commit -m "Add .gitignore to exclude IDE files"
git push origin main
```

## 9. 最佳实践总结

### 日常开发
1. **功能独立**：每个功能一个分支
2. **及时清理**：合并后删除feature分支
3. **保持同步**：经常从develop拉取更新
4. **写好提交信息**：清晰描述修改内容
5. **使用标签**：重要版本打标签

### 分支管理
1. **保持main稳定**：main分支应该随时可部署
2. **使用语义化版本**：规范的版本号管理
3. **定期同步**：开发过程中定期从develop拉取更新
4. **小步提交**：频繁提交，减少冲突范围

### 团队协作
1. **使用Pull Request**：代码审查和讨论
2. **遵循命名规范**：统一的分支命名约定
3. **文档维护**：保持README和CHANGELOG更新
4. **测试驱动**：合并前确保测试通过

这份指南涵盖了从基础操作到高级分支管理的完整Git工作流程，适合个人项目和小团队开发使用。