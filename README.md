# 糖尿病患病几率评估站

这是一个纯静态网页项目，入口文件是 `index.html`。无需后端、数据库或构建步骤，可以部署到任意静态网站托管平台，部署后所有人都能通过公开链接访问。

## 可用部署方式

### Vercel

1. 将本文件夹上传到 GitHub 仓库。
2. 在 Vercel 中导入该仓库。
3. Framework Preset 选择 `Other` 或保持默认。
4. Build Command 留空。
5. Output Directory 使用 `.`。
6. 部署完成后，Vercel 会生成一个公开访问链接。

### Netlify

1. 将本文件夹上传到 GitHub 仓库，或直接拖拽整个文件夹到 Netlify。
2. Publish directory 设置为 `.`。
3. Build command 留空。
4. 部署完成后，Netlify 会生成一个公开访问链接。

### GitHub Pages

1. 将本文件夹上传到 GitHub 仓库。
2. 打开仓库的 Settings。
3. 进入 Pages。
4. Source 选择要部署的分支。
5. Folder 选择 `/root`。
6. 保存后等待 GitHub Pages 生成公开链接。

## 本地打开

直接用浏览器打开 `index.html` 即可预览页面。

## 说明

页面中的概率由前端问卷分值推算，仅供健康科普参考，不作为医学诊断依据。具体情况请咨询专业医生。
