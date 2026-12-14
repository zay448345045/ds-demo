# ds-demo

`hollow-wake` 浏览器客户端镜像，构建自 [arianna-arpg/hollow-wake-mmo](https://github.com/arianna-arpg/hollow-wake-mmo) 的 `web/`（commit `e453ded`）。

原始来源记录见 [source.md](./source.md)：`https://hollow-wake.tokengremlin.chatgpt.site/`（该源站对非浏览器客户端返回 Cloudflare 403，无法直接抓取，故改用开源仓库自行构建）。

## 访问

- GitHub Pages：`https://zay448345045.github.io/ds-demo/`
- 游戏需要权威服务端（WebSocket），纯静态部署只能到登录/连接界面；在页面里填服务端地址与账号令牌后才会进入游戏。可用 `?server=wss://host:port/ws` 预填。

## GitHub Pages 加速方案

GitHub Pages 国内单连接吞吐很低，1.8 MB 主包会出现长时间卡在加载层。入口 `index.html` 内置引导脚本，按以下优先级取资源：

| 顺序 | 加速源 | 形式 |
|---|---|---|
| 1 | `https://gh.jsdelivr.fyi/` | `<proxy>/https://raw.githubusercontent.com/zay448345045/ds-demo/v1/<path>` |
| 2 | `https://github.fxxk.dedyn.io/` | 同上 |
| 3 | `https://cdn.jsdelivr.net/gh/zay448345045/ds-demo@v1/` | jsDelivr 固定 tag |
| 4 | 同源相对路径 | 兜底 |

要点：

- 加速站代理 raw 文件返回 `content-type: text/plain`，**不能**直接用于 `<script type="module" src>`。引导脚本改为 `fetch` 取文本 → `new Blob([code], {type:'text/javascript'})` → `URL.createObjectURL` → `import(blobURL)`，`window.__ASSET_ROOT__` 记录选中的资源根。
- CSS 同样取回文本，把 `url(./xxx)` 改写为加速源绝对地址后以内联 `<style>` 注入。
- 仅在 `*.github.io` 域名或带 `?accel=1` 时探测加速源；探测超时 6 s，全部失败则回退同源。
- 构建为单包（`cssCodeSplit:false` + `inlineDynamicImports`），避免多 chunk 相对 import 在 blob 上下文中失效。
- 引用固定 tag（`v1`）而非 `main`，规避 CDN 缓存漂移。

## 更新流程

```bash
cd hollow-wake-mmo/web
npm ci
npx vite build                     # 单包产物：dist/assets/index-*.js + style-*.css
# 用 build 生成的 index.html 中的文件名替换入口脚本里的 ASSETS 常量
# 创建新 tag（v2、v3…）并同步修改 index.html 中的 TAG 常量
```

## 本地验证记录

- 加载层 `#boot` 在禁用缓存下 2.27 s 隐藏，canvas 1280×800 正常绘制，控制台 0 错误。
- 唯一 404 为 `/ws`（未启动游戏服务端，属预期）。
- `?accel=1` 强制探测时，三条加速线路在 v1 产物推送前均 404，随后按逻辑回退同源并成功启动。
