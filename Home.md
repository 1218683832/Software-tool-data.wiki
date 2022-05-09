一、jeeweixin.com<br/>
http://jeeweixin.com/
提供软件工具资料
编程语言
面试指南
jeeweixin项目源码

二、最完整Android Studio插件整理<br/>
https://blog.csdn.net/iblade/article/details/105388597?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ELandingCtr%7EHighlightScore-1.queryctrv2&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ELandingCtr%7EHighlightScore-1.queryctrv2&utm_relevant_index=2<br/>
已选用：<br/>
1、Android Parcelable code generator<br/>
JavaBean序列化，快速实现Parcelable接口。<br/>
Usage: Press ALT + Insert (or your equivalent keybinding for code generation) in your editor and select Parcelable. <br/><br/>
2、JsonOnlineViewer<br/>
在Android Studio中请求、调试接口<br/>
For open viewer go to View > JSONViewer<br/><br/>
3、代码审查的功能（Analyze-Inspect Code…）<br/><br/>
5、PermissionsDispatcher<br/>
自动生成6.0权限的代码<br/><br/>
6、tabnine<br/>
搜索最好的Android代码。(Studio里面直接可以搜到此插件)<br/>
https://www.tabnine.com/?from=codota<br/><br/>
7、Alibaba Java Coding Guidelines<br/>
https://plugins.jetbrains.com/plugin/10046-alibaba-java-coding-guidelines<br/>
Alibaba Java Coding Guidelines plugin support.<br/><br/>
8、generates Kotlin data classes from JSON<br/>
Usage:Right click on package -> Generate class from JSON -> Copy json, type class name -> Check field names and types -> Generate<br/><br/>
9、Android Drawable Preview<br/>
Render drawable instead of default icon. Supports binary and vector images<br/><br/>
10、Translation<br/><br/>
11、AndroidSourceViewer<br/>
https://plugins.jetbrains.com/plugin/10187-androidsourceviewer<br/>
Android Studio 在线查看 Android 和 Java 指定版本源码插件<br/>
支持查看 Android / Java 任意版本源码<br/>
支持对比 Android / Java 任意两个版本源码差异<br/>
支持 Android 官网文档查看和方法定位<br/>
Usage:选中类名 -> 右键 -> 
四个可选（1.View Android Source
2.Diff Android Source
3.Android Developer Reference
4.Android Source Search）<br/><br/>
12、SelectorChapek for Android<br/>
通过资源文件命名自动生成Selector文件。<br/>
Usage:Right click on package -> Generate Android Selectors<br/><br/>
13、Android Postfix Completion<br/>
可根据后缀快速完成代码，这个属于拓展吧，系统已经有这些功能，如sout、notnull等，这个插件在原有的基础上增添了一些新的功能<br/>
https://plugins.jetbrains.com/plugin/7775-android-postfix-completion<br/>
.toast<br/>
Create and show Toast<br/>
Toast.makeText(context, expr, Toast.LENGTH_SHORT).show();<br/>
.log<br/>
Log<br/>
Log.d("log", expr);<br/>
.logd<br/>
If BuildConfig.DEBUG is true, Log message.<br/>
Log.d("log", expr);<br/>
.find<br/>
Typed FindView<br/>
(ViewType) findViewById(expr);<br/>
.isemp<br/>
isEmpty<br/>
TextUtils.isEmpty(expr);<br/>
.vg<br/>
? View.VISIBLE : View.GONE;<br/>
(expr) ? View.VISIBLE : View.GONE;<br/><br/>
14、Android Localizationer<br/>
可用于将项目中的 string 资源自动翻译为其他语言的 Android Studio/IntelliJ IDEA 插件<br/>
https://plugins.jetbrains.com/plugin/7629-android-localizationer<br/>
15、GitHub Copilot<br/>
https://copilot.github.com/<br/>
16、Alibaba Cloud AI Coding Assistant <br/>

三、最完整 python 库整理<br/>
1、史上最全 Python 爬虫工具列表大全，赶快收藏一波<br/>
这个列表包含与网页抓取和数据处理的Python库。<br/>

1 网络<br/>

通用<br/>

urllib -网络库(stdlib)。<br/>

requests -网络库。<br/>

grab – 网络库（基于pycurl）。<br/>

pycurl – 网络库（绑定libcurl）。<br/>

urllib3 – Python HTTP库，安全连接池、支持文件post、可用性高。<br/>

httplib2 – 网络库。<br/>

RoboBrowser – 一个简单的、极具Python风格的Python库，无需独立的浏览器即可浏览网页。<br/>

MechanicalSoup -一个与网站自动交互Python库。<br/>

mechanize -有状态、可编程的Web浏览库。<br/>

socket – 底层网络接口(stdlib)。<br/>

Unirest for Python – Unirest是一套可用于多种语言的轻量级的HTTP库。<br/>

hyper – Python的HTTP/2客户端。<br/>

PySocks – SocksiPy更新并积极维护的版本，包括错误修复和一些其他的特征。作为socket模块的直接替换。<br/>

异步<br/>

treq – 类似于requests的API（基于twisted）。<br/>

aiohttp – asyncio的HTTP客户端/服务器(PEP-3156)。<br/>

2 网络爬虫框架<br/>
功能齐全的爬虫<br/>

grab – 网络爬虫框架（基于pycurl/multicur）。<br/>

scrapy – 网络爬虫框架（基于twisted），不支持Python3。<br/>

pyspider – 一个强大的爬虫系统。<br/>

cola – 一个分布式爬虫框架。<br/>

其他

portia – 基于Scrapy的可视化爬虫。<br/>

restkit – Python的HTTP资源工具包。它可以让你轻松地访问HTTP资源，并围绕它建立的对象。<br/>

demiurge – 基于PyQuery的爬虫微框架。<br/>

3 HTML/XML解析器<br/>
通用<br/>

lxml – C语言编写高效HTML/ XML处理库。支持XPath。<br/>

cssselect – 解析DOM树和CSS选择器。<br/>

pyquery – 解析DOM树和jQuery选择器。<br/>

BeautifulSoup – 低效HTML/ XML处理库，纯Python实现。<br/>

html5lib – 根据WHATWG规范生成HTML/ XML文档的DOM。该规范被用在现在所有的浏览器上。<br/>

feedparser – 解析RSS/ATOM feeds。<br/>

MarkupSafe – 为XML/HTML/XHTML提供了安全转义的字符串。<br/>

xmltodict – 一个可以让你在处理XML时感觉像在处理JSON一样的Python模块。<br/>

xhtml2pdf – 将HTML/CSS转换为PDF。<br/>

untangle – 轻松实现将XML文件转换为Python对象。<br/>

清理<br/>

Bleach – 清理HTML（需要html5lib）。<br/>

sanitize – 为混乱的数据世界带来清明。<br/>

4 文本处理<br/>
用于解析和操作简单文本的库。<br/>

通用<br/>
difflib – （Python标准库）帮助进行差异化比较。<br/>
Levenshtein – 快速计算Levenshtein距离和字符串相似度。<br/>
fuzzywuzzy – 模糊字符串匹配。<br/>
esmre – 正则表达式加速器。<br/>
ftfy – 自动整理Unicode文本，减少碎片化。<br/>
转换<br/>
unidecode – 将Unicode文本转为ASCII。<br/>
字符编码<br/>
uniout – 打印可读字符，而不是被转义的字符串。<br/>
chardet – 兼容 Python的2/3的字符编码器。<br/>
xpinyin – 一个将中国汉字转为拼音的库。<br/>
pangu.py – 格式化文本中CJK和字母数字的间距。<br/>
Slug化<br/>
awesome-slugify – 一个可以保留unicode的Python slugify库。<br/>
python-slugify – 一个可以将Unicode转为ASCII的Python slugify库。<br/>
unicode-slugify – 一个可以将生成Unicode slugs的工具。<br/>
pytils – 处理俄语字符串的简单工具（包括pytils.translit.slugify）。<br/>
通用解析器<br/>
PLY – lex和yacc解析工具的Python实现。<br/>
pyparsing – 一个通用框架的生成语法分析器。<br/>
人的名字<br/>
python-nameparser -解析人的名字的组件。<br/>
电话号码<br/>
phonenumbers -解析，格式化，存储和验证国际电话号码。<br/>
用户代理字符串<br/>
python-user-agents – 浏览器用户代理的解析器。<br/>
HTTP Agent Parser – Python的HTTP代理分析器。<br/>

5 特定格式文件处理<br/>
解析和处理特定文本格式的库。<br/>

通用<br/>
tablib – 一个把数据导出为XLS、CSV、JSON、YAML等格式的模块。<br/>
textract – 从各种文件中提取文本，比如 Word、PowerPoint、PDF等。<br/>
messytables – 解析混乱的表格数据的工具。<br/>
rows – 一个常用数据接口，支持的格式很多（目前支持CSV，HTML，XLS，TXT – 将来还会提供更多！）。<br/>
Office<br/>
python-docx – 读取，查询和修改的Microsoft Word2007/2008的docx文件。<br/>
xlwt / xlrd – 从Excel文件读取写入数据和格式信息。<br/>
XlsxWriter – 一个创建Excel.xlsx文件的Python模块。<br/>
xlwings – 一个BSD许可的库，可以很容易地在Excel中调用Python，反之亦然。<br/>
openpyxl – 一个用于读取和写入的Excel2010 XLSX/ XLSM/ xltx/ XLTM文件的库。<br/>
Marmir – 提取Python数据结构并将其转换为电子表格。<br/>
PDF<br/>
PDFMiner – 一个从PDF文档中提取信息的工具。<br/>
PyPDF2 – 一个能够分割、合并和转换PDF页面的库。<br/>
ReportLab – 允许快速创建丰富的PDF文档。<br/>
pdftables – 直接从PDF文件中提取表格。<br/>
Markdown<br/>
Python-Markdown – 一个用Python实现的John Gruber的Markdown。<br/>
Mistune – 速度最快，功能全面的Markdown纯Python解析器。<br/>
markdown2 – 一个完全用Python实现的快速的Markdown。<br/>
YAML<br/>
PyYAML – 一个Python的YAML解析器。<br/>
CSS<br/>
cssutils – 一个Python的CSS库。<br/>
ATOM/RSS<br/>
feedparser – 通用的feed解析器。<br/>
SQL<br/>
sqlparse – 一个非验证的SQL语句分析器。<br/>
HTTP<br/>
HTTP<br/>
http-parser – C语言实现的HTTP请求/响应消息解析器。<br/>
微格式<br/>
opengraph – 一个用来解析Open Graph协议标签的Python模块。<br/>
可移植的执行体<br/>
pefile – 一个多平台的用于解析和处理可移植执行体（即PE）文件的模块。<br/>
PSD<br/>
psd-tools – 将Adobe Photoshop PSD（即PE）文件读取到Python数据结构。<br/>

6 浏览器自动化与仿真<br/>
selenium – 自动化真正的浏览器（Chrome浏览器，火狐浏览器，Opera浏览器，IE浏览器）。<br/>
Ghost.py – 对PyQt的webkit的封装（需要PyQT）。<br/>
Spynner – 对PyQt的webkit的封装（需要PyQT）。<br/>
Splinter – 通用API浏览器模拟器（selenium web驱动，Django客户端，Zope）。<br/>

7 电子邮件<br/>
电子邮件解析库<br/>

flanker – 电子邮件地址和Mime解析库。<br/>
Talon – Mailgun库用于提取消息的报价和签名。<br/>

8 网页内容提取<br/>
提取网页内容的库。<br/>

HTML页面的文本和元数据<br/>

newspaper – 用Python进行新闻提取、文章提取和内容策展。<br/>

html2text – 将HTML转为Markdown格式文本。<br/>

python-goose – HTML内容/文章提取器。<br/>

lassie – 人性化的网页内容检索工具<br/>

micawber – 一个从网址中提取丰富内容的小库。<br/>

sumy -一个自动汇总文本文件和HTML网页的模块<br/>

Haul – 一个可扩展的图像爬虫。<br/>

python-readability – arc90 readability工具的快速Python接口。<br/>

scrapely – 从HTML网页中提取结构化数据的库。给出了一些Web页面和数据提取的示例，scrapely为所有类似的网页构建一个分析器。<br/>

视频<br/>

youtube-dl – 一个从YouTube下载视频的小命令行程序。<br/>

you-get – Python3的YouTube、优酷/ Niconico视频下载器。<br/>

维基<br/>

WikiTeam – 下载和保存wikis的工具。<br/>

2、<br/>
谷歌浏览器安装xpath使用<br/>
谷歌浏览的插件，目的是可以定位到具体的元素中，实时验证xpath是不是正确<br/>
谷歌插件下载位置：https://chrome.google.com/webstore/search/xpath%20helper<br/>

9、Matplotlib <br/>
Matplotlib 是一个非常强大的 Python 画图工具，我们可以使用该工具将很多数据通过图表的形式更直观的呈现出来。<br/>
Matplotlib 可以绘制线图、散点图、等高线图、条形图、柱状图、3D 图形、甚至是图形动画等等。<br/>
Matplotlib 通常与 NumPy 和 SciPy（Scientific Python）一起使用，这种组合广泛用于替代 MatLab，是一个强大的科学计算环境，有助于我们通过 Python 学习数据科学或者机器学习。<br/>
SciPy 是一个开源的 Python 算法库和数学工具包。<br/>
SciPy 包含的模块有最优化、线性代数、积分、插值、特殊函数、快速傅里叶变换、信号处理和图像处理、常微分方程求解和其他科学与工程中常用的计算。<br/>
NumPy 是 Python 语言的一个扩展程序库，支持大量的维度数组与矩阵运算，此外也针对数组运算提供大量的数学函数库。<br/>

10、图形用户界面工具包<br/>
Tkinter, wxPython, Qt 或 GTK+ 向应用程序嵌入式绘图提供了应用程序接口<br/>

11、Flask，Flask 是一个使用 Python 语言编写的 Web 框架，它可以让你高效的编写 Web 程序<br/>
https://read.helloflask.com/c0-preface<br/>

12、itchat ：实现微信API相关接口<br/>

13、使用itchat-uos，2017年后，新注册的微信基本登录不了网页版，itchat-uos版本利用统信UOS的网页版微信，可以让你绕过网页微信的登录限制。你只需要执行下条命令便能复活itchatpip install itchat-uos然后再import itchat就可以使用了<br/>