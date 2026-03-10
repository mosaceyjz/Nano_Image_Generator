# Dify Cyberpunk Web

一个可直接放到 GitHub Pages 的静态网页：输入提示词和参考图后，调用 Dify Workflow API 生成图片。

## 文件

- `index.html`: 主页面（赛博朋克风 UI + API 调用逻辑）

## 快速使用

1. 打开 `index.html`。
2. 填写 `API URL`（默认是 `.../v1/workflows/run`）。
3. 填写 `API Key`。
4. 输入需求描述，可选上传参考图。
5. 点击 `Generate Image`。

## 关于字段名

页面默认发送：

- `inputs.description`: 需求描述
- `inputs.file`: 参考图 base64（可选）

如果你的 Dify 工作流输入变量不是这两个名称，请在页面中修改：

- `提示词字段名`
- `图片字段名`

## 注意事项

- 如果前端直连 Dify 出现 CORS 报错，需要在网关放开跨域，或增加后端中转服务。
- 不建议把固定 API Key 写死在公开仓库。页面提供本地保存配置（localStorage），不会自动提交到 Git。
