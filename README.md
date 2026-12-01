# 经济学学术主页 · GitHub Pages 模板

这是一个由四个独立页面组成、不依赖插件、无需安装软件的静态网站。双击 index.html 即可本地预览。白底、深蓝链接、学术风格字体，支持手机和点击展开论文摘要。所有方括号内容均为待填写资料，不代表真实经历或论文。

## 页面与文件

| 文件 | 内容 |
| --- | --- |
| index.html | 首页：个人介绍、照片、研究方向和联系方式 |
| research.html | 研究：论文列表和可展开的摘要 |
| cv.html | 简历：教育经历、任职信息和 CV 下载位置 |
| teaching.html | 教学：课程与助教经历 |
| style.css | 四个页面共用的字体、颜色、布局和手机适配样式 |

姓名、页眉和页脚在四个页面中分别维护，修改时请同步更新。样式只需编辑 style.css。用本地文件预览或在 GitHub Pages 发布都能正常跳转。

## 1. 填写资料

用文本编辑器分别打开四个 HTML 文件，替换所有方括号内容，包括页面标题、姓名、职位、学校、研究方向、介绍、论文、课程和邮箱。个人简介可以先用英文；也可以换成中文。如果整站改为中文，请把文件顶部 lang="en" 改成 lang="zh-CN"。

- 没有发表论文：删除 Publications 标题和其后的占位段落。
- 不需要某篇论文：删除对应的 <article> 到 </article>。
- 增加论文：复制一段 <article> 到 </article>，再替换内容。
- 照片：把照片存为 files/photo.jpg；按 index.html 中的注释替换照片占位区。
- CV：把自己的简历存为 files/cv.pdf；按 cv.html 中的注释添加下载链接。
- 论文：存为 files/paper-1.pdf，把标题改为 <h4><a href="files/paper-1.pdf">真实论文标题</a></h4>，删除“Paper PDF: not yet added”段落。
- 邮箱：按 index.html 中的注释添加 mailto 链接。
- 填写完成后删除最上方 TEMPLATE PREVIEW 提示及其对应 HTML 注释。

导航点击后会打开独立页面；每个页面都能直接通过网址访问，刷新后仍停留在该页面。

文件名大小写必须和链接一致。不需要购买模板或安装 Jekyll、Node.js。

## 2. 在 GitHub 发布（浏览器操作）

1. 登录 GitHub，新建一个 Public（公开）仓库，名称必须为 你的用户名.github.io。例如用户名是 alice，则仓库名为 alice.github.io。
2. 勾选 Add README 并创建仓库。
3. 解压本压缩包。进入 academic-homepage 文件夹，把 index.html、research.html、cv.html、teaching.html、style.css、.nojekyll 以及 files 文件夹中的实际文件上传到仓库。index.html 必须位于仓库最外层，不要上传整个 academic-homepage 外层文件夹。压缩包本身不会自动变成网站。
4. 浏览器上传路径：仓库 Code → Add file → Upload files，上传后点击 Commit changes。
5. 打开仓库 Settings → Pages。
6. Build and deployment → Source 选择 Deploy from a branch。
7. Branch 选择 main，文件夹选择 / (root)，点击 Save。
8. 等待部署完成。网址是 https://你的用户名.github.io/ 。首次发布或更新可能需要约 10 分钟。

GitHub Free 的公开仓库支持 GitHub Pages。使用 github.io 地址无需另购域名。此模板无需付费服务器；个人域名为可选的另行购买项目。

官方说明：https://docs.github.com/en/pages/quickstart

## 3. 以后更新

在 GitHub 仓库里打开需要更新的 HTML 文件 → 点击铅笔 Edit → 修改 → Commit changes。论文和 CV 可以在 files 文件夹上传、替换。每次提交后网站会重新部署。

## 发布前检查

- 所有占位文字已替换，没有不适用的学术经历或论文状态。
- 上传的 PDF、图片和代码均适合公开；仓库及网站内容将公开可见。
- 用手机和电脑检查布局、邮箱与每个 PDF 链接。
- 尚未提供真实文件时，模板不会显示无效的下载按钮。

如果此前上传过单页版本，请覆盖 index.html，并补充上传另外三个 HTML 文件和 style.css。发布设置不用更改。

当前包仅包含多页模板，尚未连接或发布到你的 GitHub 账号。
