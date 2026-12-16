# FNSKU 扫描器

只识别 Amazon FNSKU 的 Code 128 条码。

- 仅启用 Code 128 解码，忽略 QR、UPC、EAN 等其他码制
- 只保留以 `X00` 开头的结果，非 FNSKU 会被忽略
- 支持摄像头实时扫描、单张图片、图片文件夹批量扫描
- 连续扫描与批量扫描时对相同码值自动去重
- 模糊、反光、低光图片会进行对比度增强、锐化及自适应阈值等预处理
- 全部在本机完成识别，不上传图片

在线地址：https://marszoumlg.github.io/fnsku-scanner/
