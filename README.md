# 乌托邦的香蕉 · Utopia Banana

一个可以探索的 Three.js 浮岛作品集，包括自动贩卖机、邮箱、收音机、天气和飞行机器人。此发布版使用 v166 的运行资产。

## 本地启动

安装 Node.js 22，在仓库根目录运行：

```sh
npm ci
npm run dev
```

打开终端中显示的本地地址。

## 生产构建和预览

```sh
npm run build
npm run preview
```

静态网站位于 `dist/`。Cloudflare Pages 使用仓库根目录，生产分支为 `main`，构建命令为 `npm run build`，输出目录为 `dist`。

页面入口是 `index.html`，交互代码位于 `src/`，模型、音乐、字体和作品图片位于 `public/`。主场景和备用场景使用 glTF 和相邻的二进制分块，部署时请一同保留。
