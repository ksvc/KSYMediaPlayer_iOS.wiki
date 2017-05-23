### 原始音视频数据获取

#### 描述
在播放过程中，可以通过设置block的方式使得SDK将解码后的视频或音频数据上抛出来

#### 说明
* 解码后的视频数据格式为YUV
* 解码后的音频数据格式为PCM
* 上抛的音频和视频数据是经过同步处理的
* 如果希望由上层来进行渲染动作，而不是底层播放器，建议将播放器属性[shouldHideVideo](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/shouldHideVideo)设置为YES，底层则不再进行视频的渲染，不建议采用不绑定view的方式来隐藏画面
* 如果希望由上层控制音频输出，建议将播放器属性[shouldMute](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/shouldMute)设置为YES
      
#### 方法
* 视频数据上抛的回调方法  
[@property (nonatomic, copy) KSYPlyVideoDataBlock videoDataBlock](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/videoDataBlock)
* 音频数据上抛的回调方法  
[@property (nonatomic, copy) KSYPlyAudioDataBlock audioDataBlock](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/audioDataBlock)
### KSYAVWriter


将音频数据和视频数据写为MP4音视频文件或MP4纯音频文件。


#### 1.初始化KSYAVWriter类

将KSYAVWriter类实例化

```	    
//初始化KSYAVWriter类
_AVWriter = [[KSYAVWriter alloc]initWithDefaultCfg];
```

#### 2.设置文件存储路径
url 为文件在沙盒中的存储路径。

```	    
//初始化KSYAVWriter类
_AVWriter = [[KSYAVWriter alloc]initWithDefaultCfg];
//设置待写入的文件名
[_AVWriter setUrl:[NSURL URLWithString:[NSString stringWithFormat:@"%@%s", NSHomeDirectory(), "/Documents/PlayerRec.mp4"]]];
```

#### 3.获取视频源的音视频相关信息
 该方法负责将视频源的音视频流等相关信息传递给KSYAVWriter类。KSYMediaInfo 为媒体信息类。
 
```
-(void)initPlayer
{
[_AVWriter setMediaInfo:(KSYMediaInfo *)mediaInfo];
}
```

#### 4.开始写入
该方法负责设置MP4输出文件的码率等一系列音视频相关的参数。

```
//初始化KSYAVWriter类
_AVWriter = [[KSYAVWriter alloc]initWithDefaultCfg];
//设置待写入的文件名
[_AVWriter setUrl:[NSURL URLWithString:[NSString stringWithFormat:@"%@%s", NSHomeDirectory(), "/Documents/PlayerRec.mp4"]]];
//开始写入
[_AVWriter setMediaInfo:_player.mediaInfo];
[_AVWriter startRecord];
```
#### 5.接收视频类型的CMSampleBuffer数据写入输出文件
负责接收视频类型的CMSampleBuffer数据。

```
 _player.videoDataBlock = ^(CMSampleBufferRef sampleBuffer){
 //写入视频sampleBuffer
 [weakSelf.AVWriter 
 processVideoSampleBuffer:sampleBuffer];
 };
```
#### 6.接收音频类型的CMSampleBuffer数据写入输出文件
负责接收音频类型的CMSampleBuffer数据。

```
_player.audioDataBlock = ^(CMSampleBufferRef sampleBuffer){
//将上抛的音频数据保存为音频文件
[weakSelf.AVWriter processAudioSampleBuffer:sampleBuffer];
};
```
#### 7.停止写入音视频数据，按指定路径保存文件

停止写入音视频数据并生成指定文件。

```
(IBAction)onStopVideo {
if (_player) {
  //停止写入
  [_AVWriter stopRecord];
    }
    }
```