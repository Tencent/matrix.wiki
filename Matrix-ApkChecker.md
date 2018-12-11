### 简介

**Matrix**是微信终端自研和正在使用的一套APM（Application Performance Management）系统。
**Matrix-ApkChecker** 作为Matrix系统的一部分，是针对android安装包的分析检测工具，根据一系列设定好的规则检测apk是否存在特定的问题，并输出较为详细的检测结果报告，用于分析排查问题以及版本追踪。Matrix-ApkChecker以一个jar包的形式提供使用，通过命令行执行 *java -jar ApkChecker.jar* 即可运行。

### 功能
			
Matrix-ApkChecker 当前主要包含以下功能

- 读取manifest的信息
> 从AndroidManifest.xml文件中读取apk的全局信息，如packageName、versionCode等。
	
- 按文件大小排序列出apk中包含的文件
> 列出超过一定大小的文件，可按文件后缀过滤，并且按文件大小排序
		
- 统计方法数
> 统计dex包含的方法数，并支持将输出结果按照类名(class)或者包名(package)来分组
		
- 检查是否经过了资源混淆(AndResGuard)
> 检查apk是否经过了资源混淆，推荐使用资源混淆来进一步减小apk的大小
 
- 搜索不含alpha通道的png文件
> 对于不含alpha通道的png文件，可以转成jpg格式来减少文件的大小
		
- 检查是否包含多个ABI版本的动态库
> so文件的大小可能会在apk文件大小中占很大的比例，可以考虑在apk中只包含一个ABI版本的动态库
	
- 搜索未经压缩的文件类型
> 某个文件类型的所有文件都没有经过压缩，可以考虑是否需要压缩
	
- 统计apk中包含的R类以及R类中的field count
> 编译之后，代码中对资源的引用都会优化成int常量，除了R.styleable之外，其他的R类其实都可以删除
	
- 搜索冗余的文件
> 对于两个内容完全相同的文件，应该去冗余
	
- 检查是否有多个动态库静态链接了STL
> 如果有多个动态库都依赖了STL，应该采用动态链接的方式而非多个动态库都去静态链接STL
	
- 搜索apk中包含的无用资源
> apk中未经使用到的资源，应该予以删除
		
- 搜索apk中包含的无用assets文件
> apk中未经使用的assets文件，应该予以删除
	
- 搜索apk中未经裁剪的动态库文件
> 动态库经过裁剪之后，文件大小通常会减小很多


### 示例分析
下面，我们对一个示例apk使用Matrix-ApkChecker进行检查，并根据检查的结果进行针对性的减包优化。

从Matrix-ApkChecker的输出结果中可以看到示例apk的相关全局信息如下图所示：

![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07851c6f0b932c36a50ee1)

示例apk中包含的文件按类型统计如下图所示：
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07858c6f0b932c36a50ee6)

对于示例apk，我们使用Matrix-ApkChecker进行了全面检查，主要发现以下几个问题：

- png文件（不包括**.9.png**）未经压缩，可以考虑一定程度的压缩
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0785d06f0b932c36a50ee7)

- 存在一些冗余的文件，文件内容相同的文件应该只保留一份
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0786006f0b932c36a50ee8)

- 存在无用资源，包括未使用的系统support包中的资源、第三方资源包中的无用资源以及示例app定义的资源
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0786356f0b932c36a50eec)

- 存在无用的assets资源，应该删除
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0786756f0b932c36a50eef)

针对上述Matrix-ApkChecker检测出来的问题，做如下针对性的优化：

- 首先删除冗余文件
> *res/drawable-xxxhdpi* 目下存在与 *res/drawable* 目录内容相同的文件，删除 *res/drawable* 目录下的 *icon.png* 以及 *round.png*。 删除之后，可以看到示例apk中png文件缩小了**23.89** KB 。
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50efb)

- 将png文件转换成**webp**格式
> 从示例输出中可以看到，示例apk的 **minSdkVersion** 是18，android对于API >= 18的版本已经支持透明的webp。使用**Android Studio**自带的webp转换功能，选择无损压缩，将部分png文件（不含 *.9.png* ）转成webp之后，示例apk的大小缩小了 **7.03** KB
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50efc)

- 删除无用的assets文件
> 将assets/music目录下的 *.mp3* 文件删除，示例apk的大小缩减了 **69.39** KB
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50ef4)

- 删除无用资源
> 可以看到删除之后，apk中无用资源大大减少，同时示例apk中arsc文件大小缩减了 **36.99** KB
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50ef8)

<br/>
经过上述优化，示例apk的大小一共缩减了 **137.3** KB 。

### 实现原理
首先来看下Matrix-ApkChecker的整体工作流程
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50ef7)

 <br/>
1.输入的Apk文件首先会经过UnzipTask处理，解压到指定目录，在这一步还会做一些全局的准备工作，包括反混淆类名（读取mapping.txt）、反混淆资源(读取resMapping.txt)、统计文件大小等。

<br/>
2.接下来的若干Task即用来实现各种检查规则，这些Task可以并行执行，下面一一简单介绍各个Task的实现方法:

<br/>

- **ManifestAnalyzeTask** 用于读取AndroidManifest.xml中的信息，如：packageName、verisonCode、clientVersion等。
>  实现方法：利用ApkTool中的 *AXmlResourceParser* 来解析二进制的AndroidManifest.xml文件，并且可以反混淆出AndroidManifest.xml中引用的资源名称。

- **ShowFileSizeTask** 根据文件大小以及文件后缀名来过滤出超过指定大小的文件，并按照升序或降序排列结果。
> 实现方法：直接利用UnzipTask中统计的文件大小来过滤输出结果。

- **MethodCountTask** 可以统计出各个Dex中的方法数，并按照类名或者包名来分组输出结果。
> 实现方法：利用google开源的 *com.android.dexdeps* 类库来读取dex文件，统计方法数。

- **ResProguardCheckTask** 可以判断apk是否经过了资源混淆
> 实现方法：资源混淆之后的res文件夹会重命名成r，直接判断是否存在文件夹r即可判断是否经过了资源混淆。

- **FindNonAlphaPngTask** 可以检测出apk中非透明的png文件
> 实现方法：通过 *java.awt.BufferedImage* 类读取png文件并判断是否有alpha通道。

- **MultiLibCheckTask** 可以判断apk中是否有针对多个ABI的so
> 实现方法：直接判断lib文件夹下是否包含多个目录。

- **CheckMultiSTLTask** 可以检测apk中的so是否静态链接STL
> 实现方法：通过nm工具来读取so的符号表，如果出现 *std::* 即表示so静态链接了STL。

- **CountRTask** 可以统计R类以及R类的中的field数目
> 实现方法：同样是利用 *com.android.dexdeps* 类库来读取dex文件，找出R类以及field数目。

- **UncompressedFileTask** 可以检测出未经压缩的文件类型
> 实现方法：直接利用UnzipTask中统计的各个文件的压缩前和压缩后的大小，判断压缩前和压缩后大小是否相等。

- **DuplicatedFileTask** 可以检测出冗余的文件
> 实现方法：通过比较文件的MD5是否相等来判断文件内容是否相同。

- **UnusedResourceTask** 可以检测出apk中未使用的资源，对于getIdentifier获取的资源可以加入白名单
> 实现方法：
（1）过读取R.txt获取apk中声明的所有资源得到declareResourceSet；
（2）通过读取smali文件中引用资源的指令（包括通过reference和直接通过资源id引用资源）得出class中引用的资源classRefResourceSet；
（3）通过ApkTool解析res目录下的xml文件、*AndroidManifest.xml* 以及 *resource.arsc* 得出资源之间的引用关系；
（4）根据上述几步得到的中间数据即可确定出apk中未使用到的资源。

- **UnusedAssetsTask** 可以检测出apk中未使用的assets文件
> 实现方法：搜索smali文件中引用字符串常量的指令，判断引用的字符串常量是否某个assets文件的名称

- **UnStrippedSoCheckTask** 可以检测出apk中未经裁剪的动态库文件
> 实现方法：使用nm工具读取动态库文件的符号表，若输出结果中包含*no symbols*字样则表示该动态库已经过裁剪

<br/>
3.每个Task的输出结果保存在json对象中，然后通过 *OutputFormater* 来对输出结果进一步加工（可以转成html格式），也可以实现自己的OutputFormater自定义输出内容的格式。

### Matrix-ApkChecker 的特点
- 以可执行jar的方式提供使用，便于应用到持续集成系统中
> 微信在Jenkins上部署了Matrix-ApkChecker来检查编译产出的Apk，并将结果输出到APM系统中汇总分析。

- 可通过扩展Task自定义更多的检查规则
> 前述所有的检查Task都是继承自ApkTask，开发者也可以通过继承ApkTask类来扩展实现自定义的检查规则。

- 可自定义检查的输出结果格式，便于将检查结果展示在UI
> Matrix-ApkChecker支持json格式和html格式的输出结果，默认的输出结果包含了最详尽的信息，开发者可以通过自定义输出结果的Formater来过滤精简输出信息。
只需要以下三步就可以实现自定义的输出结果格式：
	1.继承TaskJsonResult或者TaskHtmlResult来精简自定义每个Task的输出信息
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0788c46f0b932c36a50f0b)	
	2.继承TaskResultRegistry并在其中注册自定义输出格式的名称和实现类
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0788c36f0b932c36a50f09)
3.将上述实现类打包成jar，并在Manifest文件中声明注册类的信息
	![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0788c46f0b932c36a50f0a)
	最后在使用Matrix-ApkChecker时通过`--formatJar` 参数指定自定义输出格式的jar包。

### 在微信终端APM系统中的应用
微信终端监控系统使用 Matrix-ApkChecker 来监测微信每个版本的apk大小变化，并针对每个版本提出优化issue和优化的suggesstion。

- 版本追踪
从下图可以直观看到微信多个版本的apk大小变化趋势。

![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50efa)

- 版本issue
针对每个版本提出可以优化的issue，如下图所示：
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c0788c46f0b932c36a50f0a)
- 版本详情

可以进一步查看某个版本apk的详情。下图显示了该版本各类型文件的占比情况：
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50ef9)
对于该版本可能存在的问题，也会给出对应的suggesstion ：
![图片标题](https://yunpan.oa.tencent.com/note/api/file/getImage?fileId=5c07879b6f0b932c36a50ef5)


### 未来计划
Matrix系统将在不久之后开源出去，Matrix-ApkChecker作为其中一部分也将随同Matrix一起开源。欢迎大家使用Matrix来监控和持续提高App的质量，也欢迎大家提出各种意见和建议。

