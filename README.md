# Grand Luxury Tree · 3D 粒子照片圣诞树

一棵由数千粒子组成的 3D 圣诞树，可以把自己的照片挂成拍立得悬浮在树上，支持聚合 / 散开 / 聚焦三种形态，鼠标拖拽旋转视角。

> 本项目基于开源仓库 [electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（MIT License）改造部署，原作者：Pan Wang / electronicminer。

## ✨ 功能

- **粒子圣诞树**：Three.js 渲染，金色粒子 + 光晕 + 飘雪，树体自动呼吸旋转。
- **上传照片**：点「Select Files」选多张本地照片，或「Select Folder」选整个文件夹，照片会变成带金框的拍立得挂到树上。
- **三种形态**：
  - 🎄 TREE 聚合：粒子收成一棵完整的树；
  - ✨ SCATTER 散开：粒子与照片炸裂成星云漂浮；
  - 🔍 FOCUS：随机放大一张照片查看。
- **鼠标 / 触摸**：拖拽旋转视角，点击照片聚焦；按 `H` 隐藏界面，按 `S` 显示统计面板。
- **可选手势控制**：点「Enable Gesture」授权摄像头后，张开手掌散开、握拳聚合、捏合聚焦（依赖 MediaPipe 模型）。

## 🖥️ 本地运行

项目使用 ES Modules，**不能直接双击 `index.html` 打开**（会有 CORS 报错），需要起一个本地静态服务器：

```bash
# Python
python -m http.server 8123
# 浏览器访问 http://127.0.0.1:8123/
```

## 🚀 部署到 GitHub Pages

1. 新建一个 Public 仓库；
2. 把 `index.html` 推送到仓库根目录；
3. 仓库 `Settings → Pages`，Source 选 `main` 分支、目录 `/ (root)`；
4. 等待约 1 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。

## ⚠️ 说明

- **手势识别**需要摄像头权限，且 AI 模型从 Google CDN 加载；在国内普通网络 / 微信内置浏览器里可能加载失败。这不影响拖拽旋转和上传照片等基础功能。
- 照片只在当前浏览器本地展示，不会上传到任何服务器。
- 依赖的 Three.js 与 MediaPipe 均通过 jsDelivr CDN 引入，首次打开需联网。

## 📄 许可

MIT License，详见 [LICENSE](LICENSE)。
