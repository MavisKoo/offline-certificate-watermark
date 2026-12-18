# 离线证照水印工具

[在线演示](https://maviskoo.github.io/offline-certificate-watermark/) · [下载离线版](https://maviskoo.github.io/offline-certificate-watermark/download.html) · [备用下载 ZIP](https://github.com/MavisKoo/offline-certificate-watermark/archive/refs/heads/gh-pages.zip) · [更新记录](CHANGELOG.md)

给营业执照、法人身份证等图片批量添加用途水印。只需一个 HTML 文件，无需安装或启动服务器。

## 如何使用

1. 点击[下载离线版](https://maviskoo.github.io/offline-certificate-watermark/download.html)，浏览器会自动下载 `offline-certificate-watermark.html`。如未自动下载，点击下载页的「下载离线版 HTML」。下载后双击文件，用浏览器打开。
2. 在「常用证照」中分别选择营业执照和法人身份证。以后用同一浏览器打开同一文件，可直接载入原图，也可单独更换或移除。
3. 输入用途，例如「办理银行开户」，预览会显示「仅供办理银行开户之用，他用无效」。在「空白自定义」中可另选多张图片，自行填写整句水印。
4. 调整颜色、字体、不透明度、字号、角度及间隔，单张下载或下载全部。支持 PNG、JPEG 和 WebP。

常用证照示例：`20261218-营业执照-仅供办理银行开户之用，他用无效.png`。自定义模式使用原文件名（去掉扩展名）代替证照名称。

如浏览器拦截 HTML 下载，可使用上方「备用下载 ZIP」，解压后双击 `offline-certificate-watermark.html`。

## 图片存储

- 在线演示仅在当前页面处理图片，不写入证照数据库。请用虚构样图体验。
- 离线版通过浏览器 IndexedDB 保存常用证照原图，未额外加密。请在自己的设备和浏览器账户中使用。清除浏览器数据可能导致已存图片丢失，请保留原文件。
- 两种模式都使用 Canvas 在本机生成图片。请勿将真实证照、导出文件或含个人信息的截图提交到仓库。

## 来源与许可

MavisKoo 于 2026-12-18 在 [sleepybear1113/offline-picture-watermark](https://github.com/sleepybear1113/offline-picture-watermark) 基础上修改，新增证照模板、用途输入、分步界面和文件命名规则。感谢上游项目 [jzsn2018/offline-photo-watermark](https://github.com/jzsn2018/offline-photo-watermark) 和 [joyqi/sfz](https://github.com/joyqi/sfz)。

本项目遵循 [GNU GPL v3](LICENSE)。原版页面保留在 `watermark.html`。
