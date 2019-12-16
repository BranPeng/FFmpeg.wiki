**权限申请：**

Info.plist中添加 Camera和Microphone访问权限

**引入WebRTC库：**

1、通过WebRTC源码编译出WebRTC库，然后再项目中手动引入它

2、WebRTC官方会定期发布编译好的WebRTC库，可以使用Pod方式进行安装（GoogleWebRTC）

**获取本地视频：**

WebRTC库引入成功后，就可以开始真正的WebRTC之旅了。

在获取视频之前，首先要选择使用哪个视频设备采集数据。在WebRTC中，我们可以通过RTCCameraVideoCapture类获取所有的视频设备。

```
NSArray *devices =[RTCCameraVideoCapture captureDevices];
AVCaptureDevice *device = devices[0];
```

光有设备不行，还要清楚从设备中采集的数据放到哪里，这样才能将其展示出来。

WebRTC提供了一个专门的类，即RTCVideoSource，有两层含义：  
    1、表明它是视频源。当要展示视频的时候，就从这里获取数据  
    2、它也是一个终点，即：当从视频设备采集到视频数据时，要交给它暂存起来  

RTCCameraVideoCapture，专门用于操作设备的类，通过它，可以自如的控制视频设备了。

**信令驱动：**

在任何系统中，都可以说是信令是系统的灵魂。例如，由谁来发起呼叫；媒体协商时，什么时间发哪种SDP都是有信令控制的。

客户端命令：  
      1、join，用户加入房间  
      2、leave，用户离开房间  
      3、message，端到端命令（offer，answer，candidate）  

服务端命令：  
      1、joined，用户已加入  
      2、leaved，用户已离开  
      3、other_joined，其他用户已加入  
      4、bye，其他用户已离开  
      5、full，房间已满  

信令状态机



