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
[@property (nonatomic, copy) KSYPlyAudioDataBlock audioDataBlock]
(https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/audioDataBlock)