# TRITIA 封建迷信解决方案

基于开源项目 [yijie.ai](https://github.com/790395245/yijie.ai) 改造的静态占卜/解读站点。

## 功能模块
- 奇门遁甲 / 六爻 / 紫微斗数 / 大六壬 排盘
- AI 解读（已接入智谱 GLM `glm-5`，API 烘焙在前端，打开即用）
- 主页哲学文案（生命如同一套智能系统……）

## 部署到 GitHub Pages
1. 在 GitHub 新建一个空仓库（如 `tritia`）。
2. 将本目录全部内容（含 `.nojekyll`、`404.html`、`assets/`、`index.html`、`favicon.png`）推送到仓库 `main` 分支根目录。
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch` → `main` / `root` → Save。
4. 等待 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。

> 资源使用相对路径，部署到任意子路径（项目页）都能直接打开，无需改配置。

## 注意事项
- API key 编译在前端 JS 中，**链接不要公开给不可信的人**，否则额度会被他人使用。
- 智谱接口 CORS 为反射 Origin，任意域名均可调用，部署后无需额外加白名单。
- 如需换模型/base url，可在网页内「设置」面板覆盖（仅存浏览器本地）。
- 源码与构建配置在 `yijie.ai/`（已改 `vite.config.ts` 的 `base: './'`）。
