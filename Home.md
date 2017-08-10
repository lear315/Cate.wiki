Welcome to the Cate wiki!

# Cocoscreator&&Typescript开发

>TypeScript 是一种由微软开发的自由和开源的编程语言。它是 JavaScript 的一个严格超集，并添加了可选的静态类型和基于类的面向对象编程。TypeScript 的设计目标是开发大型应用，然后转译成 JavaScript 运行。由于 TypeScript 是 JavaScript 的超集，任何现有的 JavaScript 程序都是合法的 TypeScript 程序。Cocos Creator 的很多用户之前是使用其他强类型语言（如 C++/C#）来编写游戏的，因此在使用 Cocos Creator 的时候也希望能够使用强类型语言来增强项目在较大规模团队中的表现。从 v1.5 版本开始 Cocos Creator 支持在项目中使用 TypeScript 编写脚本，用户的源码可以完全使用 TypeScript，或者 TypeScript 和 JavaScript 混合使用。[引自cocos的介绍](http://www.cocos.com/docs/creator/scripting/typescript.html)


## 环境安装(win下为例)

1. 安装nodejs,主要是用它的包安装管理器npm.建议8.x以上版本.尽量使用默认安装路径,添加环境变量的选项勾起来.

    下载地址: []()https://nodejs.org/en/download/

2. 安装typescript,切记以管理员运行打开cmd,因为typescript会被安装到C:\Users\Administrator下,确保有足够的权限

    ```> npm install -g typescript```

3. 安装Cocoscreator,选择1.5以上版本才支持ts

    下载地址: []()http://www.cocos.com/download

4. 安装Vscode,是一款微软开发目前对开发者非常友好的免费开源IDE,也是CocosCreator推荐并提供相关插件的编辑器.强烈建议使用它.

    下载地址: []()https://code.visualstudio.com/

5. 安装或者更新到Chrome最新版本,强调,重要.低版本在vscode调试的时候可能会出现莫名其妙的问题.要统一规避掉

6. 以上软件都安装好后,打开creator新建一个ts的项目([具体方法](http://www.cocos.com/docs/creator/scripting/typescript.html))
配置脚本编辑器,打开偏好设置-数据编辑-外部脚本编辑器.使用vscode作为脚本开发的IDE.creator内置也有自己的ide,不过没什么优化的,打开一个helloworld都要好几秒,不要用它.

7. 配置工作流,打开菜单栏-开发者-vscode工作流,把更新vscode智能提示数据,安装vscode扩展插件,添加typyscript项目配置,添加chrome debug配置这些东西都加上.双击项目工程Script下的任一脚本就会打开vscode了.选择vscode的调试选项卡(第四个),点击设置小图标,会出现Creator Debug:Luanch Chroeme.

8. 选择vscode的插件选项卡(第五个),检查是否安装Debugger for Chrome插件,没有的话在应用商店中搜索安装插件.在creator中打开人口场景,vscode中F5调试就可以运行项目工程,可以进行断点,查看堆栈等vs中常用的功能,极大地方便开发.

9. vscode推荐插件安装(非必须):
    vscode-icons(文件图标优化)
    Clipboard History(强大的剪贴板)
    TypeScript Importer


