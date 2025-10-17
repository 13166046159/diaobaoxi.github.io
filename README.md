# 个人主页网站

一个现代化、响应式的个人主页网站，可直接部署到 Gitee Pages。

## 🌟 特性

- **现代化设计**：采用简洁优雅的设计风格
- **响应式布局**：完美适配桌面端、平板和移动设备
- **交互动画**：流畅的滚动动画和悬停效果
- **SEO优化**：完善的meta标签和语义化HTML
- **性能优化**：懒加载、防抖等性能优化技术
- **易于定制**：清晰的代码结构，便于修改和扩展

## 📁 项目结构

```
simple/
├── index.html          # 主页面文件
├── styles.css          # 样式文件
├── script.js           # JavaScript交互文件
└── README.md           # 项目说明文档
```

## 🚀 快速开始

### 本地预览

1. 克隆或下载项目文件
2. 直接在浏览器中打开 `index.html` 文件
3. 或使用本地服务器（推荐）：
   ```bash
   # 使用Python
   python -m http.server 8000
   
   # 使用Node.js
   npx serve .
   
   # 使用PHP
   php -S localhost:8000
   ```

### 自定义内容

编辑 `index.html` 文件，修改以下内容：

1. **个人信息**：
   - 修改 `<title>` 标签中的名称
   - 更新 `.hero-title` 中的姓名
   - 修改 `.hero-subtitle` 中的职业描述

2. **关于我部分**：
   - 更新 `.about-text` 中的个人介绍
   - 修改 `.about-stats` 中的统计数据

3. **技能部分**：
   - 在 `.skills-grid` 中添加或修改技能项
   - 更新图标和技能名称

4. **项目展示**：
   - 替换 `.project-card` 中的项目信息
   - 更新项目图片、描述和链接

5. **联系信息**：
   - 修改 `.contact-methods` 中的联系方式
   - 更新社交媒体链接

## 🎨 样式定制

### 颜色主题

在 `styles.css` 文件的 `:root` 选择器中修改CSS变量：

```css
:root {
    --primary-color: #4f46e5;      /* 主色调 */
    --secondary-color: #06b6d4;    /* 辅助色 */
    --accent-color: #8b5cf6;       /* 强调色 */
    --text-primary: #1f2937;       /* 主文本色 */
    --text-secondary: #6b7280;     /* 次要文本色 */
    /* 更多颜色变量... */
}
```

### 字体

修改 `body` 选择器中的 `font-family` 属性：

```css
body {
    font-family: 'Your-Font', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
```

## 📱 响应式设计

网站已针对以下设备进行优化：

- **桌面端**：1200px 及以上
- **平板端**：768px - 1199px
- **移动端**：767px 及以下

## 🔧 部署到 Gitee Pages

### 步骤1：创建Gitee仓库

1. 登录 [Gitee](https://gitee.com/)
2. 点击右上角的 "+" 号，选择 "新建仓库"
3. 填写仓库信息：
   - 仓库名称：建议使用 `username.gitee.io`（其中username是你的用户名）
   - 设置为公开仓库
   - 勾选 "使用Readme文件初始化这个仓库"

### 步骤2：上传文件

**方法一：Web界面上传**
1. 进入创建的仓库
2. 点击 "上传文件"
3. 将 `index.html`、`styles.css`、`script.js` 文件拖拽上传
4. 填写提交信息，点击 "提交"

**方法二：Git命令行**
```bash
# 克隆仓库
git clone https://gitee.com/username/username.gitee.io.git
cd username.gitee.io

# 复制文件到仓库目录
# 将项目文件复制到此目录

# 提交文件
git add .
git commit -m "添加个人主页文件"
git push origin master
```

### 步骤3：开启Gitee Pages

1. 在仓库页面，点击 "服务" → "Gitee Pages"
2. 选择要部署的分支（通常是 master）
3. 点击 "启动" 按钮
4. 等待部署完成，获取访问链接

### 步骤4：访问网站

部署成功后，你可以通过以下链接访问：
- `https://username.gitee.io`（如果仓库名为 username.gitee.io）
- `https://username.gitee.io/repository-name`（其他仓库名）

## 🔄 更新网站

当你修改了网站内容后：

1. 将更新的文件上传到Gitee仓库
2. 在Gitee Pages页面点击 "更新" 按钮
3. 等待重新部署完成

## 📝 自定义建议

### 添加新的部分

1. 在 `index.html` 中添加新的 `<section>` 元素
2. 在 `styles.css` 中添加对应的样式
3. 在导航菜单中添加链接

### 集成第三方服务

- **Google Analytics**：在 `<head>` 中添加跟踪代码
- **联系表单**：集成 Formspree 或其他表单服务
- **评论系统**：添加 Gitalk 或 Valine 评论系统

### 性能优化

- 压缩图片文件
- 使用CDN加载字体和图标
- 启用浏览器缓存

## 🛠️ 技术栈

- **HTML5**：语义化标记
- **CSS3**：现代CSS特性，Flexbox，Grid
- **JavaScript (ES6+)**：原生JavaScript，无框架依赖
- **Font Awesome**：图标库
- **Google Fonts**：网络字体

## 📄 许可证

本项目采用 MIT 许可证。你可以自由使用、修改和分发。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目！

## 📞 支持

如果你在使用过程中遇到问题，可以：

1. 查看 [Gitee Pages 官方文档](https://gitee.com/help/articles/4136)
2. 在项目中提交 Issue
3. 联系项目维护者

---

**祝你使用愉快！** 🎉