# 🎮 羊了个羊游戏 - GitHub Pages 部署指南

## ⚠️ 重要提醒

**GitHub Pages 要求文件必须在仓库的根目录，而不是在文件夹里！**

## 📋 正确的上传步骤

### 方法 1：通过 GitHub 网页界面上传（推荐）

1. **创建新仓库**
   - 访问 https://github.com/new
   - Repository name: `sheep-game`（或任何你喜欢的名字）
   - 选择 **Public**（必须是公开仓库）
   - ✅ **不要勾选** "Add a README file"
   - 点击 "Create repository"

2. **上传文件**
   - 在新仓库页面，点击 **"uploading an existing file"** 链接
   - **解压缩 sheep-game-github-pages.zip**
   - 进入解压后的文件夹
   - **选择所有文件**：
     - `index.html` 文件
     - `assets` 文件夹（整个文件夹）
     - `README.md` 文件
   - **直接拖拽**到 GitHub 上传区域
   - 确保看到：
     ```
     index.html
     assets/card_1.png
     assets/card_2.png
     ...（其他文件）
     ```
   - 在 "Commit changes" 填写：`初始提交`
   - 点击 **"Commit changes"**

3. **启用 GitHub Pages**
   - 点击仓库顶部的 **Settings**（设置）
   - 左侧菜单找到 **Pages**
   - **Source**: 选择 `Deploy from a branch`
   - **Branch**: 选择 `main`，文件夹选择 `/ (root)`
   - 点击 **Save**

4. **等待部署完成**
   - 页面会显示：`Your site is live at https://你的用户名.github.io/sheep-game/`
   - 等待 1-3 分钟
   - 刷新页面，看到绿色勾勾 ✅ 表示部署成功
   - 点击链接访问你的游戏！

### 方法 2：使用 Git 命令行

```bash
# 1. 解压文件
unzip sheep-game-github-pages.zip
cd sheep-game-github-pages

# 2. 初始化仓库
git init
git add .
git commit -m "初始提交"

# 3. 连接到 GitHub（替换你的用户名和仓库名）
git branch -M main
git remote add origin https://github.com/你的用户名/sheep-game.git

# 4. 推送到 GitHub
git push -u origin main
```

然后按照方法 1 的第 3-4 步启用 GitHub Pages。

## 🔧 常见问题排查

### 问题 1：404 File not found

**原因**：文件没有在根目录

**解决方案**：
- 确保 `index.html` 在仓库根目录，而不是在子文件夹里
- 在仓库首页应该直接看到 `index.html` 和 `assets` 文件夹
- **错误示例**：
  ```
  sheep-game/
    └── dist/
        ├── index.html  ❌ 错误！index.html 不应该在 dist 文件夹里
        └── assets/
  ```
- **正确示例**：
  ```
  sheep-game/
    ├── index.html  ✅ 正确！index.html 在根目录
    └── assets/
  ```

### 问题 2：图片不显示

**原因**：assets 文件夹路径不对

**解决方案**：
- 确保 `assets` 文件夹与 `index.html` 在同一级目录
- 在仓库首页应该看到 `assets` 文件夹，点击进去能看到所有图片

### 问题 3：页面显示但样式错乱

**原因**：浏览器缓存

**解决方案**：
- 按 `Ctrl + F5`（Windows）或 `Cmd + Shift + R`（Mac）强制刷新
- 或者清除浏览器缓存

### 问题 4：一直显示 "Your site is ready to be published"

**原因**：部署还在进行中

**解决方案**：
- 等待 1-3 分钟
- 刷新 Settings > Pages 页面
- 查看仓库的 Actions 标签页，确认部署任务完成

## 📱 分享你的游戏

部署成功后，你的游戏链接是：

```
https://你的GitHub用户名.github.io/仓库名/
```

例如：
- 用户名：`xiaoming`
- 仓库名：`sheep-game`
- 游戏链接：`https://xiaoming.github.io/sheep-game/`

把这个链接分享给朋友就可以了！支持手机和电脑访问。

## ✅ 验证部署成功

1. 访问你的 GitHub Pages 链接
2. 应该看到游戏界面
3. 所有图片都能正常显示
4. 点击"开始游戏"能正常进入关卡

---

**如果还有问题，请检查：**
1. 仓库是否设置为 Public（公开）
2. index.html 是否在根目录
3. GitHub Pages 的 Branch 设置是否正确
