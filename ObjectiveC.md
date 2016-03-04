### Object-C代码规范
================
*   [概述](#概述)
    *   [宗旨](#宗旨)
*   [命名](#命名)
    *   [基本原则](#基本原则)
    *   [命名空间](#命名空间)
    *   [控制器命名](#控制器命名)
    *   [方法名](#方法名)
    *   [协议名](#协议名)
    *   [通知命名](#通知命名)
    *   [临时变量](#临时变量)
    *   [常量命名](#常量命名)
*   [内容区块化](#内容区块化)
    *   [区块化](#区块化)
    *   [花括号](#花括号)
    *   [空格](#空格)
*   [其它](#其他)
    *   [反斜杠](#backslash)
    *   [自动链接](#autolink)
*   [参考](#参考)

* * *

##概述

<h3>宗旨</h3>
代码规范的目标是实现代码 「易读性」「 可扩展性」「高效性」 

易读性，无论如何，都是最重要的，不仅能够让整个开发团队的成员很容易阅读彼此的代码，同时也能够让新加入的团员更快速的理解整个代码结构，迅速进入开发阶段。

可扩展性，代码可扩展性直接决定整个项目的开发周期，开扩展性高的代码更容易应对产品不断更新的需求。

高效性，一方是指开发的高效性，一方面是代码运行高效性（无冗余代码）。在这个时间就是金钱的时代，能够减少开发时间，就是最好的成本节约。

总之， 代码规范就是为了提高开发效率，增强代码强壮性，让产品有更完美的表现。

##命名

<h3>基本原则</h3>
  * 数字字母下划线组成，不能以数字开头
  * 仿照Cocoa命名风格，使用长命名风格，遵循驼峰命名法
  * 文件名，类名以大写字母开头，变量名以小写字母或_开头  
例：
<pre><code>NSString *1str;  错误
  NSString *Name;    错误
  shopviewcontroller;  错误

  NSString *fileName;  正确
  ShopDetailViewController;  正确
</code></pre>

<h3>命名空间</h3>
  * 类名，protocol，C函数，常量，结构体和枚举应带有命名空间前缀
  * 类方法不要带前缀，结构体字段也不要带前缀  
例：
<pre><code>AFURLSessionManager
@protocol AFURLResponseSerialization &lt;NSObject, NSSecureCoding, NSCopying>
typedef NS_ENUM(NSInteger, AFNetworkReachabilityStatus) {
      AFNetworkReachabilityStatusUnknown          = -1,
      AFNetworkReachabilityStatusNotReachable     = 0,
      AFNetworkReachabilityStatusReachableViaWWAN = 1,
      AFNetworkReachabilityStatusReachableViaWiFi = 2,
};
</code></pre>

<h3>控制器命名</h3>
以 shop shopDetail shopList为例
<pre><code>//OK
ShopViewController
ShopDetailViewController
ShopListViewController

//对于数据列表统一使用ListViewController结尾，不要带table view 或者 collection view
//ok
ShopListViewController

//不推荐
ShopListTableViewController
ShopListCollectionViewController

//试图控制器都要以controller结尾
//不推荐
ShopListView
ShopDetailView
</code></pre>

<h3>方法名</h3>
  * 以get set开头方法名有特殊含义，不要随便定义
  * 以小写字母开头，然后混合使用大小写字母，参数名以小写字母开头   
  标准模板：
<pre><code>- (void)taskDidResume:(NSNotification *)notification;<code></pre>

  * 以下为Apple官方文档例子：
<table>
  <tr><td>Code</td><td>Commentary</td></tr>
  <tr><td>insertObject:atIndex:</td><td>Good.</td></tr>
  <tr><td>insert:at:</td><td>Not clear; what is being inserted? what does “at” signify?</td></tr>
  <tr><td>removeObjectAtIndex:</td><td>Good.</td></tr>
  <tr><td>removeObject:</td><td>Good, because it removes object referred to in argument.</td></tr>
  <tr><td>remove:</td><td>Not clear; what is being removed?</td></tr>
</table>
  示例:
<pre><code>- (id)getDelegate  //AVOID</code>
<code>- (id)delegate  //GOOD</code></pre>
<pre><code>- (void)doLogin;  //AVOID</code>
<code>- (void)login;  //GOOD</code></pre> 

<h3>协议名</h3>
协议名要于类名做区分，通常协议名以delegate dataSource结尾，也可以用ing结尾，例如NSCoding, NSCopying

<h3>通知命名</h3>
基本命名格式：通知相关类名 + do | will + UniquePartOfName + Notification   
官方示例：
<pre><code>UIKIT_EXTERN NSString *const UIApplicationDidEnterBackgroundNotification       NS_AVAILABLE_IOS(4_0);
UIKIT_EXTERN NSString *const UIApplicationWillEnterForegroundNotification      NS_AVAILABLE_IOS(4_0);
UIKIT_EXTERN NSString *const UIApplicationDidFinishLaunchingNotification;
UIKIT_EXTERN NSString *const UIApplicationDidBecomeActiveNotification;
UIKIT_EXTERN NSString *const UIApplicationWillResignActiveNotification;
UIKIT_EXTERN NSString *const UIApplicationDidReceiveMemoryWarningNotification;
UIKIT_EXTERN NSString *const UIApplicationWillTerminateNotification;
UIKIT_EXTERN NSString *const UIApplicationSignificantTimeChangeNotification;</code></pre>

AFNetworking示例：
<pre><code>NSString * const AFNetworkingTaskDidResumeNotification = @"com.alamofire.networking.task.resume";
NSString * const AFNetworkingTaskDidCompleteNotification = @"com.alamofire.networking.task.complete";
NSString * const AFNetworkingTaskDidSuspendNotification = @"com.alamofire.networking.task.suspend";
NSString * const AFURLSessionDidInvalidateNotification = @"com.alamofire.networking.session.invalidate";
NSString * const AFURLSessionDownloadTaskDidFailToMoveFileNotification = @"com.alamofire.networking.session.download.file-manager-error";</code></pre>

<h3>临时变量</h3>
  * 临时变量可以很短，但不能是缩写
  * 临时变量可是加前缀，但不能以数据类型做前缀
<pre><code>UIButton *btn  //糟糕</code>
<code>NSArray *arr1  //糟糕</code></pre>
<pre><code>float wImage  hImage  //OK</code></pre>
<pre><code>Bool bool_flag  //糟糕</code>
<code>float float_imageWidth  //糟糕</code></pre>

推荐前缀：
<table>
  <tr><td>前缀</td><td>含义</td></tr>
  <tr><td>x</td><td>坐标x</td></tr>
  <tr><td>y</td><td>坐标y</td></tr>
  <tr><td>w</td><td>宽度</td></tr>
  <tr><td>h</td><td>高度</td></tr>
  <tr><td>vc</td><td>视图控制器</td></tr>
  <tr><td>v</td><td>视图</td></tr>
</table>

<h3>常量命名</h3>
  * 对于常量的命名最好在前面加上字母k作为标记
  * 定义作为NSDictionary或者Notification等的Key值字符串时加上const关键字, 以防止被修改
  * 若常量作用域超出编译单元(实现文件), 需要在类外可见时, 使用extern关键字, 并加上该类名作为前缀. 
<pre><code>static NSTimeInterval kAnimationDuration = 0.3;</code>
<code>NSString *const UIApplicationDidEnterBackgroundNotification</code>
<code>extern NSString *const PGThumbnailSize</code></pre>

##内容区块化

<h3>区块化</h3>
  * 代码分块使用关键字#pragma mark
  *以AFNetworking为例
<pre><code>#pragma mark - NSObject

- (NSString *)description {
    return [NSString stringWithFormat:@"<%@: %p, baseURL: %@, session: %@, operationQueue: %@>", NSStringFromClass([self class]), self, [self.baseURL absoluteString], self.session, self.operationQueue];
}

#pragma mark - NSSecureCoding

+ (BOOL)supportsSecureCoding {
    return YES;
}

- (id)initWithCoder:(NSCoder *)decoder {
    NSURL *baseURL = [decoder decodeObjectOfClass:[NSURL class] forKey:NSStringFromSelector(@selector(baseURL))];
    NSURLSessionConfiguration *configuration = [decoder decodeObjectOfClass:[NSURLSessionConfiguration class] forKey:@"sessionConfiguration"];
    if (!configuration) {
        NSString *configurationIdentifier = [decoder decodeObjectOfClass:[NSString class] forKey:@"identifier"];
        if (configurationIdentifier) {
#if (defined(__IPHONE_OS_VERSION_MIN_REQUIRED) && __IPHONE_OS_VERSION_MIN_REQUIRED >= 80000) || (defined(__MAC_OS_X_VERSION_MIN_REQUIRED) && __MAC_OS_X_VERSION_MIN_REQUIRED >= 1100)
            configuration = [NSURLSessionConfiguration backgroundSessionConfigurationWithIdentifier:configurationIdentifier];
#else
            configuration = [NSURLSessionConfiguration backgroundSessionConfiguration:configurationIdentifier];
#endif
        }
    }

    self = [self initWithBaseURL:baseURL sessionConfiguration:configuration];
    if (!self) {
        return nil;
    }

    self.requestSerializer = [decoder decodeObjectOfClass:[AFHTTPRequestSerializer class] forKey:NSStringFromSelector(@selector(requestSerializer))];
    self.responseSerializer = [decoder decodeObjectOfClass:[AFHTTPResponseSerializer class] forKey:NSStringFromSelector(@selector(responseSerializer))];
    AFSecurityPolicy *decodedPolicy = [decoder decodeObjectOfClass:[AFSecurityPolicy class] forKey:NSStringFromSelector(@selector(securityPolicy))];
    if (decodedPolicy) {
        self.securityPolicy = decodedPolicy;
    }

    return self;
}

- (void)encodeWithCoder:(NSCoder *)coder {
    [super encodeWithCoder:coder];

    [coder encodeObject:self.baseURL forKey:NSStringFromSelector(@selector(baseURL))];
    if ([self.session.configuration conformsToProtocol:@protocol(NSCoding)]) {
        [coder encodeObject:self.session.configuration forKey:@"sessionConfiguration"];
    } else {
        [coder encodeObject:self.session.configuration.identifier forKey:@"identifier"];
    }
    [coder encodeObject:self.requestSerializer forKey:NSStringFromSelector(@selector(requestSerializer))];
    [coder encodeObject:self.responseSerializer forKey:NSStringFromSelector(@selector(responseSerializer))];
    [coder encodeObject:self.securityPolicy forKey:NSStringFromSelector(@selector(securityPolicy))];
}

#pragma mark - NSCopying

- (id)copyWithZone:(NSZone *)zone {
    AFHTTPSessionManager *HTTPClient = [[[self class] allocWithZone:zone] initWithBaseURL:self.baseURL sessionConfiguration:self.session.configuration];

    HTTPClient.requestSerializer = [self.requestSerializer copyWithZone:zone];
    HTTPClient.responseSerializer = [self.responseSerializer copyWithZone:zone];
    HTTPClient.securityPolicy = [self.securityPolicy copyWithZone:zone];
    return HTTPClient;
}
</code></pre>

<h3>花括号</h3>

<h3>空格</h3>

##其他

##参考
  * [Apple's Cocoa Coding Guidelines](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)
  * [Google Objective-C Style Guide](http://google.github.io/styleguide/objcguide.xml)