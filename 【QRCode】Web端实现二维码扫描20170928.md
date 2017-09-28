## 网页端实现二维码的扫描
### 解决问题：
<br/>在web端调用系统相机实现二维码的解析。
### 暂定实现：
<br/>当点击扫描按钮后，调用本地摄像头进行二维码图像采集，进行解析后，解析后的URL存放在data内，<br/>
然后加载URL显示在页面上。所用到的js文件为：zepto.js；qrcode.lib.min.js；qrcode.js，<br/>主要实现代码为QRCode.js

### 存在的问题：
1.代码中还没有对二维码内容的筛选，正在解决。
<br/>2.在pad上面解析出来的网址没有把相应的内容显示在页面上，正在解决。
<br/></br>资料参考：https://github.com/LazarSoft/jsqrcode
<br/>http://www.cnblogs.com/yisuowushinian/p/5145262.html