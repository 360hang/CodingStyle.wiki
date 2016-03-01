### Object-C代码规范
* 命名规范  
  1.文件名：大写字母开头，能代表功能模块，使用英文单词，词组（可以有+号，不要用_）
    <pre><code>
    UIButton *backNavBtn=[UIButton buttonWithType:UIButtonTypeCustom];
    backNavBtn.frame=CGRectMake(10, 21, 40,40);
    [backNavBtn addTarget:self action:@selector(backBtnClick) forControlEvents:UIControlEventTouchUpInside];
    [backNavBtn setImage:[UIImage imageNamed:@"detailback"] forState:UIControlStateNormal];
    [statusBarView addSubview:backNavBtn];
    </code></pre> 
  2.类名：大写字母开头，能代表这个类，使用英文单词，词组  
  3.变量名:小写字母开头，尽量使用英文单词，词组，  
  4.方法名：以小写字母开头，尽量使用英文句子    
  5.属性：@property (nonatomic, strong) UIImageView *topImageView;  
* 内容规范  
  1.严格遵循MVC架构，数据一定要入model层，主要参照TableViewController  
  2.内容段落化 #pragma mark  
  3.严禁功能代码拷贝粘贴  
  4.变量定义位置，公共变量定义在.h文件，私有变量定义在.m文件  
  5.方法定义位置，公共方法定义在.h文件，私有方法定义在.m文件，包括静态方法  
* 公共控件规范  
  1.能重复使用代码块 ，都要考虑封装成公共控件  
  2.封装时注意可扩展性  
  3.尽量使用类方法（+）  
* iOS API规范  
  1.尽量避免使用已被抛弃API  
  2.尽量使用有助于提高开发效率技术  
* 资源文件规范  
  1.所有资源都放在Asset文件夹中  