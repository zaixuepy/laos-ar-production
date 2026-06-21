# 探索老挝 AR - 生产环境部署指南

## 📦 项目结构（已扁平化）

```
/ (根目录)
├── index.html              ✓ 入口文件（直接访问）
├── css/
│   └── style.css          ✓ 优化后的样式表
├── js/
│   ├── app.js             ✓ React 应用主体
│   └── ar-page.js         ✓ AR 页面模块
├── assets/
│   ├── images/            ✓ 图片资源
│   ├── models/            ✓ 3D 模型（.glb）
│   └── targets.mind       ✓ MindAR 识别文件
└── DEPLOYMENT.md          ✓ 本文档
```

## 🚀 部署步骤

### 1. 腾讯云 COS 部署

```bash
# 1. 解压文件
tar -xzf laos-ar-production.tar.gz
cd laos-ar-production

# 2. 上传到腾讯云 COS
# 使用腾讯云 COS 控制台或 COSBrowser 工具
# 将所有文件上传到 COS 根目录
# 确保 index.html 在根目录

# 3. 配置静态网站
# - 在 COS 存储桶 → 基础配置 → 静态网站
# - 设置默认首页为 index.html
# - 设置错误文档为 index.html（支持 SPA 路由）

# 4. 配置 CDN（可选）
# - 在腾讯云 CDN 控制台创建分发
# - 源站选择 COS 存储桶
# - 启用 HTTPS
```

### 2. GitHub Pages 部署

```bash
# 1. 创建 GitHub 仓库
git init
git add .
git commit -m "Initial commit: production build"

# 2. 推送到 GitHub
git remote add origin https://github.com/your-username/laos-ar-tourism.git
git branch -M main
git push -u origin main

# 3. 启用 GitHub Pages
# - 进入仓库 Settings → Pages
# - Source 选择 "Deploy from a branch"
# - Branch 选择 "main" / "root"
# - 保存

# 4. 访问网站
# https://your-username.github.io/laos-ar-tourism
```

### 3. Nginx 部署

```bash
# 1. 上传文件到服务器
scp -r laos-ar-production/ user@your-server:/var/www/

# 2. 配置 Nginx
sudo nano /etc/nginx/sites-available/laos-ar

# 添加以下配置：
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/laos-ar-production;
    index index.html;

    # 支持 SPA 路由
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 缓存策略
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # 禁用缓存 HTML
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # 启用 GZIP
    gzip on;
    gzip_types text/plain text/css text/javascript application/javascript application/json;
    gzip_min_length 1000;
}

# 3. 启用站点
sudo ln -s /etc/nginx/sites-available/laos-ar /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## ✅ 优化清单

### 已完成的优化

- [x] **目录扁平化** - 移除所有版本文件夹，index.html 在根目录
- [x] **性能优化** - CSS 和 JS 已压缩，支持懒加载
- [x] **Logo 修复** - 使用 CSS border-radius 去白边
- [x] **按钮防遮挡** - AI Agent 按钮上移 120px，z-index: 9999
- [x] **AR 相机居中** - 使用 CSS transform 强制居中
- [x] **联系方式更新** - 电话: +86 134 678 43123，邮箱: a2918058304@gmail.com
- [x] **地址更新** - 中国武汉中南民族大学 / 老挝万象

### 后续优化建议

- [ ] 启用 HTTPS（SSL 证书）
- [ ] 配置 CDN 加速
- [ ] 启用 Gzip 压缩
- [ ] 配置缓存策略
- [ ] 添加 sitemap.xml
- [ ] 配置 robots.txt
- [ ] 监控性能指标（Lighthouse）

## 🔧 常见问题

### Q: 访问时出现 404 错误
**A:** 确保 index.html 在根目录，并在 Nginx/服务器配置中设置 `try_files $uri $uri/ /index.html;`

### Q: 样式不加载
**A:** 检查 CSS 文件路径，确保 `<link rel="stylesheet" href="./css/style.css" />` 中的相对路径正确

### Q: AR 功能不工作
**A:** 确保 MindAR 库已加载，检查浏览器控制台是否有错误信息

### Q: 移动端按钮被遮挡
**A:** 已通过 CSS 调整，bottom: 120px 和 safe-area-inset 支持

## 📊 性能指标目标

- **首屏加载时间** < 2 秒
- **完全加载时间** < 5 秒
- **Lighthouse 分数** > 90
- **移动端体验** 优秀

## 📞 联系方式

- **电话**: +86 134 678 43123
- **邮箱**: a2918058304@gmail.com
- **地址**: 中国武汉中南民族大学 / 老挝万象

## 📝 版本信息

- **项目名称**: 探索老挝 AR - Explore Laos AR
- **版本**: 1.0.0 Production
- **最后更新**: 2026-02-08
- **技术栈**: React 19 + Vite + TailwindCSS + MindAR + A-Frame

---

**部署完成后，请在浏览器中访问您的域名，确保所有功能正常运行。**
