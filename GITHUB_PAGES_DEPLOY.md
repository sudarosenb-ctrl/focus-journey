# 专注旅程 PWA - GitHub Pages 部署说明

## 推荐方式：项目站点

1. 登录 https://github.com
2. 右上角 `+` → `New repository`
3. 仓库名建议：`focus-journey`
4. 选择 `Public`
5. 创建仓库
6. 点击 `Add file` → `Upload files`
7. 把本文件夹里的全部文件上传到仓库根目录：
   - index.html
   - manifest.json
   - service-worker.js
   - icons 文件夹
   - .nojekyll
   - README.md
8. 点击 `Commit changes`
9. 进入 `Settings` → `Pages`
10. Source 选择 `Deploy from a branch`
11. Branch 选择 `main`，Folder 选择 `/root`
12. 点击 `Save`
13. 等 1-5 分钟，页面会生成网址：

```text
https://你的用户名.github.io/focus-journey/
```

## 注意

- 不要只上传 index.html，必须把 manifest.json、service-worker.js 和 icons 文件夹一起上传。
- 如果你修改了代码，重新上传并 commit 后，GitHub Pages 会自动更新。
- PWA 安装按钮需要 HTTPS 环境；GitHub Pages 默认支持 HTTPS。
- 如果手机端短时间看不到更新，可能是浏览器或 Service Worker 缓存，需要刷新或清除站点数据。
