我会将收集到的问题或者踩过的坑更新到这里

 * vscode工作流和插件都配置好了,可是还是不能断点调试怎么办？

 > vscode的chrome调试是基于creator在本机建的服务端实现的,保证creator的打开,并选择一个.fire场景文件.检查creator右上角的端口是否和vscode的launch.json配置端口一致.

 * 安装typescript时非常慢,卡住了怎么办？

 > 科学上网,或者用cnpm(淘宝nmp镜像)

 * git进行版本控制的时候,所有的.meta都出现改变？

 > 修改.git/config在core属性下添加autocrlf = false, safecrlf = false

 * cocos官网上没有ts的demo怎么办？

 > 对呀,没有啊.靠你写了.

 * cocos官网上没有ts的demo怎么办(认真版)？

 > creator的ts与js编写上并没有泾渭分明.可以先看看[链接](http://www.cocos.com/docs/creator/scripting/typescript.html)上ts写法的特性,从丰富的js的项目入手进行对比,学习和改造.可参考的js项目[链接](https://github.com/lear315/Adc)