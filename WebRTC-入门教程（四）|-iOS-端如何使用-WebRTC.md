具体步骤如下：

* 权限申请
* 引入 WebRTC 库
* 采集并显示本地视频
* 信令驱动
* 创建音视频数据通道
* 媒体协商
* 渲染远端视频

通过上面几个小节，全面介绍如何在iOS端如何使用 WebRTC。

**申请权限**

首先，我们来看一下 iOS 端是如何获取访问音视频设备权限的。相比 Android 端而言，iOS端获取相关权限要容易很多。其步骤如下：

* 打开项目，点击左侧目录中的项目。
* 在左侧目录找到 info.plist，并将其打开。
* 点击 右侧 看到 “+” 号的地方。
* 添加 Camera 和 Microphone 访问权限。

下面这张图更清晰的展现了申请权限的步骤：

通过以上步骤，我们就将访问音视频设备的权限申请好了。申请完权限后，下面我们来看一下iOS端如何引入 WebRTC 库。

**引入WebRTC库**

在iOS端引入 WebRTC 库有两种方式：

* 第一种，是通过 WebRTC 源码编译出 WebRTC 库，然后在项目中手动引入它；
* 第二种方式，是 WebRTC 官方会定期发布编译好的 WebRTC 库，我们可以使用 Pod 方式进行安装。

在本项目中，我们使用第二种方式。

使用第二种方式引入 WebRTC 库非常简单，我们只需要写个 Podfile 文件就可以了。在 Podfile 中可以指定下载 WebRTC 库的地址，以及我们要安装的库的名子。

Podfile 文件的具体格式如下:

```
source 'https://github.com/CocoaPods/Specs.git'
  
platform :ios,'11.0'

target 'WebRTC4iOS2' do

pod 'GoogleWebRTC'

end
```

* source，指定了库文件从哪里下载
* platform，指定了使用的平台及平台版本
* target，指定项目的名子
* pod，指定要安装的库

有了 Podfile 之后，在当前目录下执行 pod install 命令，这样 Pod 工具就可以将 WebRTC 库从源上来载下来。

在执行 pod install 之后，它除了下载库文件之外，会为我们产生一个新的工作空间文件，即**{project}.xcworkspace**。在该文件里，会同时加载项目文件及刚才安装好的 Pod 依赖库，并使两者建立好关联。

这样，WebRTC库就算引入成功了。下面就可以开始写我们自己的代码了。

**获取本地视频**

WebRTC 库引入成功之后，我们就可以开始真正的 WebRTC 之旅了。下面，我们来看一下如何获取本地视频并将其展示出来。

在获取视频之前，我们首先要选择使用哪个视频设备采集数据。在WebRTC中，我们可以通过RTCCameraVideoCapture 类获取所有的视频设备。如下所示：

```
NSArray<AVCaptureDevice*>* devices = [RTCCameraVideoCapture captureDevices];
AVCaptureDevice* device = devices[0];
```

通过上面两行代码，我们就拿到了视频设备中的第一个设备。简单吧！

当然，光有设备还不行。我们还要清楚从设备中采集的数据放到哪里了，这样我们才能将其展示出来。

WebRTC 为我们提供了一个专门的类，即 RTCVideoSource。它有两层含义：

一是表明它是一个视频源。当我们要展示视频的时候，就从这里获取数据；

另一方面，它也是一个终点。即，当我们从视频设备采集到视频数据时，要交给它暂存起来。

除此之外，为了能更方便的控制视频设备，WebRTC 提供了一个专门用于操作设备的类，即 RTCCameraVideoCapture。通过它，我们就可以自如的控制视频设备了。

通过上面介绍的两个类，以及前面介绍的 AVCaptureDevice，我们就可以轻松的将视频数据采集出来了。下面我们就来具体看一下代码吧！

在该代码中，首先将 RTCVideoSource 与 RTCCameraVideoCapture 进行绑定，然后再开启设备，这样视频数据就源源不断的被采集到 RTCVideoSource 中了。

```
RTCVideoSource* videoSource = [factory videoSource];
capture = [[RTCCameraVideoCapturer alloc] initWithDelegate:videoSource];
[capture startCaptureWithDevice:device
                             format:format
                                fps:fps];
```

通过上面的几行代码就可以从摄像头捕获视频数据了。

这里有一点需要特别强调一下，就是 factory 对象。在 WebRTC Native 层，factory 可以说是 “万物的根源”，像 RTCVideoSource、RTCVideoTrack、RTCPeerConnection 这些类型的对象，都需要通过 factory 来创建。 那么，factory 对象又是如何创建出来的呢？

通过下面的代码你就可以一知究竟了：

```
[RTCPeerConnectionFactory initialize];
    
//如果点对点工厂为空
if (!factory)
{
    RTCDefaultVideoDecoderFactory* decoderFactory = [[RTCDefaultVideoDecoderFactory alloc] init];
    RTCDefaultVideoEncoderFactory* encoderFactory = [[RTCDefaultVideoEncoderFactory alloc] init];
    NSArray* codecs = [encoderFactory supportedCodecs];
    [encoderFactory setPreferredCodec:codecs[2]];
    
    factory = [[RTCPeerConnectionFactory alloc] initWithEncoderFactory: encoderFactory
                                                        decoderFactory: decoderFactory];

}
```

在上面代码中，

首先要调用 RTCPeerConnectionFactory 类的 initialize 方法进行初始化；

然后创建 factory 对象。需要注意的是，在创建 factory 对象时，传入了两个参数：一个是默认的编码器；一个是默认的解码器。我们可以通过修改这两个参数来达到使用不同编解码器的目的。

有了 factory 对象后，我们就可以开始创建其它对象了。那么，紧接下来的问题就是如何将采集到的视频展示出来了。

在iOS端展示本地视频与Android端还是有很大区别的，这主要是由于不同系统底层实现方式不一样。为了更高效的展示本地视频，它们采用了不同的方式。

在iOS端展示本地视频其实非常的简单，只需要在调用 capture 的 startCaptureWithDevice 方法之前执行下面的语句就好了：

```
self.localVideoView.captureSession = capture.captureSession;
```

当然，在iOS页面初始化的时候，一定要记得定义 localVideoView 哟，其类型为 RTCCameraPreviewView！

通过上面的步骤，我们就可以看到视频设备采集到的视频图像了。

### 信令驱动

上面我们介绍了iOS端权限的申请，WebRTC库的引入，以及本地视频的采集与展示，这些功能实现起来都很简单。但接下来我们要介绍的信令就要复杂一些了。

在任何系统中，都可以说信令是系统的灵魂。例如，由谁来发起呼叫；媒体协商时，什么时间发哪种 SDP 都是由信令控制的。

对于本项目来说，它的信令相对还是比较简单，它包括下面几种信令：

客户端命令

* join，用户加入房间
* leave，用户离开房间
* message，端到端命令（offer、answer、candidate）

服务端命令

* joined，用户已加入
* leaved，用户已离开
* other_joined，其它用户已加入
* bye，其它用户已离开
* full，房间已满

这些信令之间是怎样一种关系？在什么情况下该发送怎样的信令呢？要回答这个问题我们就要看一下信令状态机了。

**信令状态机**

在 iOS 端的信令与我们之前介绍的 js端 和 Android 端一样，会通过一个信令状态机来管理。在不同的状态下，需要发不同的信令。同样的，当收到服务端，或对端的信令后，状态会随之发生改变。

在初始时，客户端处于 init/leaved 状态。

1. 在 init/leaved 状态下，用户只能发送 join 消息。服务端收到 join 消息后，会返回 joined 消息。此时，客户端会更新为 joined 状态。

2. 在 joined 状态下，客户端有多种选择，收到不同的消息会切到不同的状态: 
*     如果用户离开房间，那客户端又回到了初始状态，即 init/leaved 状态。
*     如果客户端收到 second user join 消息，则切换到 join_conn 状态。在这种状态下，两个用户就可以进行通话了。
*     如果客户端收到 second user leave 消息，则切换到 join_unbind 状态。其实 join_unbind状态与 joined 状态基本是一致的。

3. 如果客户端处于 join_conn 状态，当它收到 second user leave 消息时，也会转成 joined_unbind 状态。

4. 如果客户端是 joined_unbind 状态，当它收到 second user join 消息时，会切到 join_conn 状态。

引入 [socket.io](https://socket.io/) 库

看过我之前文章的同学应该都清楚，无论是在 js端，还是在 Android 端的实时通话中，我一直使用 socket.io库作为信令的基础库。之所以选择 [socket.io](https://socket.io/)，

* 一方面是由于它支持跨平台，这样在各个平台上我们都可以保持相同的逻辑；
* 另一方面，[socket.io](https://socket.io/) 使用简单，功能又非常强大；

不过，在 iOS 端的 [socket.io](https://socket.io/) 是用 swift 语言实现的，而我们的1对1系统则是用 Object-C 实现的。那么，就带来一个问题，在 OC (Object-C) 里是否可以直接使用 swift 编写的库呢？

答案是肯定的。我们只需要在 Podfile 中 增加 use_frameworks! 指令即可。 所以，我们的 Podfile 现在应该变成这个样子：

```
source 'https://github.com/CocoaPods/Specs.git'
  
platform :ios,'11.0'

use_frameworks!

target 'WebRTC4iOS2' do

pod 'Socket.IO-Client-Swift', '~> 13.3.0'
pod 'GoogleWebRTC'

end
```

上面 Podfile 中，每行的含义大家应该都很清楚了，我这里就不做过多讲解了。

**信令的使用**

[socket.io](https://socket.io/) 库引入成功后，下面我们来看一下何使用 [socket.io](https://socket.io/)。在 iOS 下，使用 [socket.io](https://socket.io/) 分为三步：

* 通过 url 获取 socket。有了 socket 之后我们就可建立与服务器的连接了。
* 注册侦听的消息，并为每个侦听的消息绑定一个处理函数。当收到服务器的消息后，随之会触发绑定的函数。
* 通过 socket 建立连接。
* 发送消息。

下我们我们就逐一的看它们是如何实现的吧！

**获取 socket**

在 iOS 中获取 socket 其实很简单，我们来看一下代码：

```
NSURL* url = [[NSURL alloc] initWithString:addr];
manager = [[SocketManager alloc] initWithSocketURL:url
                                            config:@{
                                            	@"log": @YES,
    											@"forcePolling":@YES,
                                                @"forceWebsockets":@YES
                                                }];
socket = manager.defaultSocket;
```

没错，通过这三行代码就可以了。至于为什么这么写我就不解释了，大家记下来就好了。这是 socket.io的固定格式。

**注册侦听消息**

使用 [socket.io](https://socket.io/) 注册一个侦听消息也非常容易，如下所示：

```
[socket on:@"joined" callback:^(NSArray * data, SocketAckEmitter * ack) {
    NSString* room = [data objectAtIndex:0];
    
    NSLog(@"joined room(%@)", room);
    
    [self.delegate joined:room];
    
}];
```

上面就是注册一个 joined 消息，并给它绑定一个匿名的处理函数。如果带来的消息还有参数的话，我们可以从 data 这个数组中获取到。

同样的道理，如果我们想注册一个新的侦听消息，可以按着上面的格式，只需将 joined 替换一下就可以了。

### 建立连接

这个就更简单了，下接上代码了：

```
[socket connect];
```

没错，只这一句连接就建好了哈！

### 发送消息

接下来，让我们看一下如何使用 socket.io 发送消息。

```
if(socket.status == SocketIOStatusConnected){
    [socket emit:@"join" with:@[room]];
}
```

socket.io 使用 emit 方法发送消息。它可以带一些参数，这些参数都被放在一个数据里。在上面的代码中，首先要判断socket是否已经处理连接状态，只有处于连接状态时，消息才能被真正发送出去。

以上就是 socket.io 的使用，是不是非常的简单？

### 创建 RTCPeerConnection
