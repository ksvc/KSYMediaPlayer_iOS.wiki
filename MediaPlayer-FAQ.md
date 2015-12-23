**1. SDK是否需要鉴权？**

需要鉴权，鉴权是个单例，在调用金山云播放SDK前需要初始化KSYPlayerAuth单例。
<pre>
NSString* time = [NSString stringWithFormat:@"%d",(int)[[NSDate date]timeIntervalSince1970]];
NSString* sk = [NSString stringWithFormat:@"THIS_IS_SK%@", time];
NSString* sksign = [self MD5:sk];
[[KSYPlayerAuth sharedInstance]setAuthInfo:@"THIS_IS_APPID" accessKey:@"THIS_IS_AK" secretKeySign:sksign timeSeconds:time];
</pre>