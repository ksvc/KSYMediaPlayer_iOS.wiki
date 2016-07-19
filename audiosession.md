## 如何正确处理AVAudioSession?
### 播放器音频操作
当每次点击开播时，active AVAudioSession操作：
<pre>
NSError *error = nil;
[[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback error:&error]；
[[AVAudioSession sharedInstance] setActive:YES error:&error]；
</pre>
当播放器完成后，不会主动调用deactive AVAudioSession操作。

此时和第三方音乐播放器的交互如下：
 1. 音乐播放器播放音乐；
 2. 音乐播放器切后台继续播放；
 3. 集成金山播放器的APP启动；
 4. APP开始直播或者点播流，此时active AVAudioSession，后台第三方音乐播放器暂停；
 5. APP停止播放；
 6. 切到第三方音乐播放器主动点播播放，开始播放音乐。

如果希望第6步无需人工操作，需要在用户停止金山播放时，主动AVAudioSession deactive:
<pre>
NSError *error = nil;
    [[AVAudioSession sharedInstance]setActive:NO withOptions:AVAudioSessionSetActiveOptionNotifyOthersOnDeactivation error:&error];
</pre>

### 播放过程中操作AVAudioSession

当使用播放器播放直播或者点播流时，调用第三方播放器播放语言信息后，可能出现以下log:
<pre>
AVAudioSession.mm:692: -[AVAudioSession setActive:withOptions:error:]: Deactivating an audio session that has running I/O. 
All I/O should be stopped or paused prior to deactivating the audio session.
</pre>
出现该log后，将导致金山播放器不再播放声音。

出现的原因是第三方播放器调用了以下操作，deactive AVAudioSession。
<pre>
NSError *error = nil;
[[AVAudioSession sharedInstance] setActive:NO error:&error]；
</pre>
此时需要APP主动active AVAudioSession:
<pre>
NSError *error = nil;
[[AVAudioSession sharedInstance] setActive:YES error:&error]；
</pre>
