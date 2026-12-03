# JAVGet 网页前端

实验性的本机媒体浏览和任务提交界面，使用 Vue 3 和 Vite。先按[项目 README 的网页服务说明](../README.md#可选网页浏览与添加任务)启动 Go 后端并取得访问密钥。

## 本地开发

使用 Node.js 22（与 CI 一致），在 `frontend/` 中运行：

```sh
npm ci
npm run dev
```

打开终端给出的地址，默认是 `http://localhost:5173`，输入后端终端显示的密钥。前端默认访问 `http://localhost:31471`。自定义地址时，用 `VITE_API_BASE` 指定后端地址，并把后端的 `JAVGET_FRONTEND_ORIGIN` 设为前端的完整来源。两端使用相同主机名，以便浏览器发送媒体会话 Cookie。

运行 `npm run build` 生成静态前端 `dist/`。浏览媒体和提交任务时仍需要 Go 后端及其使用的本机数据。
