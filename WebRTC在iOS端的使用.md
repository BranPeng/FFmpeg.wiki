**权限申请：**

Info.plist中添加 Camera和Microphone访问权限

**引入WebRTC库：**

1、通过WebRTC源码编译出WebRTC库，然后再项目中手动引入它

2、WebRTC官方会定期发布编译好的WebRTC库，可以使用Pod方式进行安装（GoogleWebRTC）

**获取本地视频：**

WebRTC库引入成功后，就可以开始真正的WebRTC之旅了。
    在获取视频之前，首先要选择使用哪个视频设备采集数据。在WebRTC中，我们可以通过RTCCameraVideoCapture类获取所有的视频设备。


