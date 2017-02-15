## 点播缓冲控制

### 1. 功能描述
播放点播时，因为数据下载的速度要高于视频播放的速度，所以在播放点播过程中不需要像直播一样下载一点数据播放一点，而可以很快的将点播文件的数据下载到本地进行缓冲，播放时从缓冲中读取数据，从而防止在播放过程中因为一小段时间网络变差导致无法连续播放。但是如果点播文件比较大，对缓冲大小不做限制时会将全部数据缓冲到本地而占用大量内存，所以引入了点播缓冲控制功能，使得缓冲数据的大小控制在设置的值之内。  

### 2. 定义
```
@property NSTimeInterval bufferTimeMax
@property NSUInteger bufferSizeMax;
```
具体参见[bufferTimeMax](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/bufferTimeMax), [bufferSizeMax](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/bufferSizeMax)


### 3. 示例代码
```
_player.bufferTimeMax = 5;
```
或者
```
_player.bufferSizeMax = 20;
```

### 4. 说明

* bufferTimeMax在直播时为直播延时控制，参见[直播时延控制](liveDelay)，在点播中以时间的方式控制缓冲数据长度，即最大缓冲bufferTimeMax设置的时长的数据（单位s）

* bufferSizeMax只对点播生效，以大小的方式控制缓冲数据长度，即最大缓冲bufferSizeMax设置的数据大小（单位MB）

* bufferTimeMax和bufferSizeMax同时设置时，将以小值为准，即满足其中任意一个条件时就不再缓冲

* bufferTimeMax在点播时默认值为1小时，bufferSizeMax默认为15M，因为实际缓冲是以小值为准，所以要单独将某一项设为比较大的值时，可能因为另一项的默认值比较小导致无效（这里主要是bufferSizeMax的默认值较小，如果单独修改time的值可能无效）

