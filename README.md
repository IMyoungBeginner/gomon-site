# gomon-site · 作品展示页

本仓库是 [gomon](https://github.com/IMyoungBeginner/gomon) 的**静态作品展示页**，通过 GitHub Pages 发布。

- 线上地址：https://IMyoungBeginner.github.io/gomon-site/
- 内容：项目简介、功能矩阵、界面实拍截图、三分钟跑起来（构建 / 部署 / 应急体检命令）、设计要点
- 技术：无构建步骤，单个 `index.html` + `assets/` 下的界面截图，托管在 GitHub Pages

> 面板本身依赖 Linux 的 `/proc`、`/sys` 与 systemd，属于**需要在服务器上运行的程序**，
> 因此本站只做静态展示与文档入口；实际运行请参考 [gomon 源码仓库](https://github.com/IMyoungBeginner/gomon)
> 的 README 与制作说明。

## 本地预览

```bash
python3 -m http.server 8080     # 然后打开 http://127.0.0.1:8080
```

## 发布

仓库设置为 `Settings → Pages → Source: Deploy from a branch`，分支 `main`、目录 `/`（根目录）。
