# memory-yearbook-photos

班级毕业纪念册的**照片数据仓库**（数据仓，不是代码仓）。

- 这里只存加密后的 `.bin` 密文（AES-256-GCM），没有密钥打不开，也不包含任何网站代码或原图。
- 网站/APK 代码在另一个仓库：**memory-yearbook**。
- 图片通过 jsDelivr（`gcore.jsdelivr.net`）取回，由网站服务器解密后显示。
- 密钥与说明见网站 `photo_enc.php` 页面；原图永远自己本地留底。
