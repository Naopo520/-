# 投前审片 · 千川素材预审

可直接通过 GitHub Pages 部署的静态网站原型。无需构建步骤、Node 依赖或服务器。

## 当前能力

- 在浏览器本地选择并预览视频，读取文件类型、大小、时长和画面尺寸。
- 从视频抽取关键帧，供人工检查画面。
- 扫描粘贴的口播/字幕文本，提示绝对化表述、功效承诺、效果保证、站外引流、促销用语和价格表述等常见风险。
- 通过人工检查清单补充行业资质、商品一致性、授权、画面质量等判断。
- 展示风险提示及修改建议，可导出 JSON 预审记录。

视频文件仅在当前浏览器会话中使用，不会上传。当前版本没有接入语音识别、OCR、画面理解或巨量千川官方审核 API，因此不会自动判断视频中的口播和画面内容，也不能保证官方审核结果。

## 用 GitHub Pages 发布

1. 将本目录中的 `index.html` 和 `README.md` 放入 GitHub 仓库根目录。
2. 打开仓库 **Settings → Pages**。
3. 选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/ (root)`，保存。
4. 等待 GitHub Pages 显示站点地址后打开。

静态网站可托管前端代码。若后续需要自动语音转写、画面 OCR/识别、团队账号或云端规则更新，需要另建后端并接入相应服务；API 密钥不要放在静态网页里。

## 规则来源

- [巨量千川准入&管控规则指引](https://school.jinritemai.com/doudian/web/articlev0/aJq691ZQMKv2)
- [巨量千川平台服务管理规范 V3.3](https://school.jinritemai.com/doudian/web/articlev0/aJqVBbdvKUrd)
- [巨量引擎规则中心](https://school.oceanengine.com/help)

审核规则可能更新；实际投放以巨量千川页面及对应行业规则为准。
