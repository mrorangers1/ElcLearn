# 注电考试通（ElcLearn）

注册电气工程师备考 PWA：课程驱动的系统学习（公共基础 / 专业基础 / 供配电），
135 节课程 + 1580 道题库 + 199 张概念卡，支持手机添加到主屏幕、**离线运行**。

## 部署（GitHub Pages）

1. 本目录全部文件已在仓库根目录（含 `.nojekyll`）；
2. 仓库 **Settings → Pages → Build and deployment → Source 选 "Deploy from a branch"**，分支选 `main`、目录选 `/ (root)`，保存；
3. 等待 1~3 分钟，访问 `https://<用户名>.github.io/ElcLearn/`。

## 手机使用（离线）

- **iPhone**：Safari 打开上述网址 → 分享 → 添加到主屏幕；
- **Android**：Chrome 打开 → 菜单 → 添加到主屏幕 / 安装应用；
- 首次打开后所有资源（课程/题库/公式字体）已被 Service Worker 缓存，**断网也能学**。

## 数据更新

内容由仓库作者本地构建后整体替换上传（PWA 会自动提示"发现新版本"，点击更新即可）。
