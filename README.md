# Siyuan Chen

极简学术个人主页。单页静态站点，包含 About me、Research interests、Publications、Projects、CV 下载和联系方式。文案来自简历，页面为英文，方便作为对外学术主页。

技术栈是 Vite 和 Tailwind CSS。页面本身是一个 HTML 文件，没有前端框架。

## 本地运行

```bash
npm install
npm run dev
```

开发服务器地址是 [http://127.0.0.1:4731](http://127.0.0.1:4731)。

## 构建

```bash
npm run build
npm run preview
```

`npm run build` 会把站点生成到 `dist/`。

## GitHub Pages

代码在 [ricole-csy/homepage](https://github.com/ricole-csy/homepage)。推到 `main` 后，`.github/workflows/pages.yml` 会构建并发布。仓库 Settings → Pages 的 Source 要选 GitHub Actions。

发布地址是 [https://ricole-csy.github.io/homepage/](https://ricole-csy.github.io/homepage/)。

## 修改

- 文案在 `index.html`
- 样式在 `src/style.css`
- 照片和视频在 `public/images/`：`portrait.jpg` 在页首；Interests 里可以横向滑动，依次是 `skiing.jpg`、`road-trip.jpg`、`guitar.jpg` 和 `skydive.mp4`
- 替换 CV 时，把新的 PDF 保存为 `public/Siyuan-Chen-CV.pdf`，下载按钮的路径不用改
