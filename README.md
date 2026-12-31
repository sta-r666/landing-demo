# 青柚校园二手（课程实训演示项目）

面向本校学生的校园闲置物品交易平台静态网站，《低代码开发实践》课程作品。

## 线上地址

- GitHub Pages 静态托管：https://sta-r666.github.io/landing-demo/
- Vercel 部署：https://landing-demo-pied.vercel.app
- 仓库地址：https://github.com/sta-r666/landing-demo

## 页面说明

| 文件 | 说明 |
| --- | --- |
| index.html | 首页落地页 |
| products.html | 商品列表（分类筛选 + 关键词搜索） |
| detail.html | 商品详情与留言咨询 |
| publish.html | 发布闲置表单 |
| login.html | 登录页 |
| register.html | 注册页 |
| faq.html | 常见问题 |
| contact.html | 联系我们 |
| about.html | 关于我们 |
| privacy.html | 隐私政策（示例文本） |
| terms.html | 服务条款（示例文本） |

## 本地运行

直接双击 `index.html` 用浏览器打开即可，样式通过 Tailwind CSS CDN 加载，无需本地安装环境。

## 部署流程

1. 在 GitHub 网页版新建公开仓库 `landing-demo`，不勾选 README。
2. Add file → 逐个上传本目录下的 HTML 文件，首页必须为 `index.html` 并放在仓库根目录。
3. 方式一（Vercel）：用 Continue with GitHub 登录 Vercel，Add New → Project，导入该仓库；Framework Preset 保持 Other，点击 Deploy，等待 Ready 后访问生成的 vercel.app 地址。
4. 方式二（GitHub Pages）：进入仓库 Settings → Pages，Source 选择 `main` 分支根目录 `/`，保存后通过 `https://sta-r666.github.io/landing-demo/` 访问。
5. 每次修改后在 GitHub 提交，Vercel 或 GitHub Pages 会自动重新发布。

## 说明

本项目为教学演示，账号与商品数据仅保存在浏览器本地，未连接真实后端；页面中的评价、价格、卖家信息均为演示数据。
