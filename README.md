# 结构健康监测可视化大屏

基于 Vue 3、Vite、Three.js 和 ECharts 的结构健康监测前端。界面中央展示 BIM 三维模型，周围展示振动、应力、位移、温度及统计图表，并提供气象、风数据页面。

## 环境要求

- Node.js 20 和 npm。
- Git 与 Git LFS；仓库中的 GLB 模型由 Git LFS 保存。
- 配套的 `sringboot_new` Spring Boot 后端及其 MySQL 数据库。前端默认连接 `http://127.0.0.1:9091`。

## 获取项目

克隆前先安装 Git LFS，并执行：

```powershell
git lfs install
git clone https://github.com/taotaowulong123/Large-visual-screen.git
cd Large-visual-screen
git lfs pull
```

`git lfs pull` 用于下载模型本体。仅下载 GitHub 源码 ZIP 可能得到 LFS 指针文件，无法作为 GLB 模型加载。

## 启动

先启动配套后端，确认其监听 `9091`，随后在前端根目录执行：

```powershell
npm ci
npm run dev
```

访问 `http://127.0.0.1:5170/model`。开发服务端口在 `vite.config.ts` 中配置，后端地址在 `public/config.json` 中配置。

进入大屏后先登录；如页面显示进入全屏的提示，点击进入。现有示例监测数据集中在 `2025-04-07` 和 `2025-04-08`，请将模型页面的日期选择为这两天之一。默认选择当天日期，可能没有历史曲线。

## 模型与资源

默认加载 `public/建工培训楼.glb`。仓库保留 `public` 中的模型、HDR、贴图和 3D Tiles 资源，所有 `.glb` 文件使用 Git LFS 跟踪。也可以使用模型页面的“加载 GLB 模型”按钮选择本地模型。

`node_modules`、构建产物、IDE 配置、日志和本地环境文件不纳入版本管理。

## 构建

```powershell
npm run build-only
```

构建输出位于 `dist`。

配套后端仓库：https://github.com/taotaowulong123/springboot。

