# 学校官网部署指南

## 方案一：GitHub Pages（推荐 - 免费）

### 步骤详解：

1. **创建GitHub账号**
   - 访问 https://github.com
   - 注册一个免费账号

2. **创建新仓库**
   - 点击右上角的 "+" 号，选择 "New repository"
   - 仓库名称：`school-website`（或任意名称）
   - 设置为 Public（公开）
   - 勾选 "Add a README file"

3. **上传网站文件**
   - 点击 "uploading an existing file"
   - 将所有文件拖拽上传：
     ```
     index.html
     about.html
     news.html
     contact.html
     css/style.css
     js/script.js
     README.md
     ```

4. **启用GitHub Pages**
   - 进入仓库的 Settings 页面
   - 滚动到 "Pages" 部分
   - Source 选择 "Deploy from a branch"
   - Branch 选择 "main"
   - 点击 Save

5. **获取网址**
   - 几分钟后，您的网站将在以下地址可访问：
   - `https://您的用户名.github.io/school-website`

### 优点：
- ✅ 完全免费
- ✅ 支持HTTPS
- ✅ 可以绑定自定义域名
- ✅ 自动部署更新

---

## 方案二：Netlify（简单快速）

### 步骤详解：

1. **访问Netlify**
   - 打开 https://www.netlify.com
   - 点击 "Sign up" 注册账号

2. **部署网站**
   - 登录后点击 "Add new site"
   - 选择 "Deploy manually"
   - 将所有网站文件打包成zip文件
   - 拖拽zip文件到部署区域

3. **获取网址**
   - 部署完成后会自动生成一个网址
   - 格式：`https://随机名称.netlify.app`
   - 可以在 Site settings 中修改网站名称

### 优点：
- ✅ 部署超级简单
- ✅ 免费额度充足
- ✅ 支持自定义域名
- ✅ 全球CDN加速

---

## 方案三：Vercel（开发者友好）

### 步骤详解：

1. **访问Vercel**
   - 打开 https://vercel.com
   - 使用GitHub账号登录

2. **导入项目**
   - 点击 "New Project"
   - 选择您在GitHub上的仓库
   - 点击 "Deploy"

3. **获取网址**
   - 自动生成网址：`https://项目名.vercel.app`

### 优点：
- ✅ 与GitHub无缝集成
- ✅ 自动部署
- ✅ 优秀的性能
- ✅ 免费使用

---

## 方案四：本地服务器（临时分享）

如果只是临时让朋友查看，可以使用：

### 使用Python简单服务器：
```bash
# 在网站文件夹中打开命令行
# Python 3
python -m http.server 8000

# 然后访问 http://localhost:8000
```

### 使用Live Server（VS Code插件）：
1. 安装VS Code
2. 安装Live Server插件
3. 右键index.html选择"Open with Live Server"

---

## 🎯 **推荐方案**

**对于长期使用，我强烈推荐 GitHub Pages：**

1. **完全免费**
2. **稳定可靠**
3. **支持自定义域名**
4. **便于维护更新**

**快速部署，推荐 Netlify：**

1. **部署最简单**
2. **速度最快**
3. **功能丰富**

---

## 📱 **移动端优化**

您的网站已经完全支持移动端访问，包括：
- 响应式布局
- 触摸友好的交互
- 移动端导航菜单

---

## 🔧 **后续维护**

网站上线后，您可以：

1. **更新内容**：直接修改HTML文件
2. **添加图片**：上传到images文件夹
3. **修改样式**：编辑CSS文件
4. **添加功能**：扩展JavaScript代码

---

## 💡 **自定义域名（可选）**

如果您有自己的域名（如 www.yangguangzhongxue.com），可以：

1. 在域名提供商处设置CNAME记录
2. 在托管平台添加自定义域名
3. 启用HTTPS证书

---

需要我帮您完成具体的部署步骤吗？我可以详细指导您操作！ 