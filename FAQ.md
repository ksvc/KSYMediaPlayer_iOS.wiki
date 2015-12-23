### SDK是否需要鉴权？

SDK需要鉴权，鉴权是个单例，在调用金山云播放SDK前需要初始化KSYPlayerAuth单例。
<pre>
NSString* time = [NSString stringWithFormat:@"%d",(int)[[NSDate date]timeIntervalSince1970]];
NSString* sk = [NSString stringWithFormat:@"THIS_IS_SK%@", time];
NSString* sksign = [self MD5:sk];
[[KSYPlayerAuth sharedInstance]setAuthInfo:@"THIS_IS_APPID" accessKey:@"THIS_IS_AK" secretKeySign:sksign timeSeconds:time];
</pre>
* THIS_IS_APPID，由金山云提供的SDK APPID，只能用于sdk鉴权。
* THIS_IS_AK，由金山云提供的SDK AK，只能用于sdk鉴权。
* THIS_IS_SK，由金山云提供的SDK SK，只能用于sdk鉴权。

**以上信息不能用于与金山云服务器端鉴权使用。**

### 如何获得播放失败的错误码

当播放时候的时候，会发送MPMoviePlayerLoadStateDidChangeNotification通知。当处理MPMoviePlayerLoadStateDidChangeNotification通知时，从notify中提取MPMoviePlayerPlaybackDidFinishReasonUserInfoKey，或者具体reason。具体代码如下：
<pre>
- (void)setupObservers
{
    [[NSNotificationCenter defaultCenter]addObserver:self
                                            selector:@selector(onPlayerDidFinished:)
                                                name:(MPMoviePlayerLoadStateDidChangeNotification)
                                              object:nil];

}
-(void)onPlayerDidFinished:(NSNotification*)notify
{
    int reason = [[[notification userInfo] valueForKey:MPMoviePlayerPlaybackDidFinishReasonUserInfoKey] intValue];
    NSLog("finish reason: %d\n", reason);
}
</pre>
具体的FinishReason请见MPMovieFinishReason，如下所示。相关描述请见**Frameworks/MediaPlayer/MPMoviePlayerController.h**
<pre>
typedef NS_ENUM(NSInteger, MPMovieFinishReason) {
    MPMovieFinishReasonPlaybackEnded,
    MPMovieFinishReasonPlaybackError,
    MPMovieFinishReasonUserExited
} NS_DEPRECATED_IOS(3_2, 9_0) __TVOS_PROHIBITED;
</pre>
