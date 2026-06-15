# 专注旅程 Focus Journey PWA MVP

这是一个旅行主题专注应用的网页版 PWA 原型。

## 已实现功能

- 专注计时：25/45/60/90 分钟 + 自定义分钟
- 本次专注进度条
- 今日专注、累计专注、连续天数统计
- 苏州旅行路线节点解锁
- 护照印章成就系统
- 最近专注记录
- localStorage 本地保存
- 离开页面提醒
- PWA manifest
- Service Worker 离线缓存
- 应用图标：192px / 512px
- 页面内“安装到桌面”状态提示

## 文件结构

```text
focus_journey_web/
├─ index.html
├─ manifest.json
├─ service-worker.js
├─ icons/
│  ├─ icon-192.png
│  └─ icon-512.png
└─ README.md
```

## 如何测试 PWA

不要直接双击 `index.html` 来测试 PWA 安装，因为 `file://` 环境通常不能注册 Service Worker。

推荐使用本地服务器：

```bash
cd focus_journey_web
python -m http.server 8080
```

然后在浏览器打开：

```text
http://localhost:8080
```

在 Chrome / Edge 中，地址栏右侧可能会出现安装按钮；也可以从浏览器菜单选择“安装应用”或“添加到主屏幕”。

## 手机上测试

最简单的方式是部署到静态网站服务：

- GitHub Pages
- Vercel
- Netlify
- Cloudflare Pages

部署后用手机浏览器打开 HTTPS 链接：

- Android Chrome：菜单 → 添加到主屏幕 / 安装应用
- iPhone Safari：分享按钮 → 添加到主屏幕

## 下一步可开发方向

1. 拆分为 Vite + Vue / React 项目
2. 增加底部 Tab：首页、专注、旅程、数据、我的
3. 增加多条城市路线
4. 增加背景音
5. 增加任务分类和周报
6. 接 Supabase / Firebase 做账号和云同步
7. 使用 Capacitor 打包为 Android / iOS App
