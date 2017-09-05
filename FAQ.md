我会将收集到的问题或者踩过的坑更新到这里

 * vscode工作流和插件都配置好了,可是还是不能断点调试怎么办？

 > vscode的chrome调试是基于creator在本机建的服务端实现的,保证creator的打开,并选择一个.fire场景文件.检查creator右上角的端口是否和vscode的launch.json配置端口一致.

 * 安装typescript时非常慢,卡住了怎么办？

 > 科学上网,或者用cnpm(淘宝nmp镜像)

 * git进行版本控制的时候,所有的.meta都出现改变？

 > 修改.git/config在core属性下添加autocrlf = false, safecrlf = false

 * creator打开项目时提示Compile error: Cannot require 'xxxxxx-xxx-xxxxxxx-xxxxx'，module not found怎么办

 > 这是creator抽风了，去把项目下的temp/x.x.x/scripts-compile-cache文件夹里的东西删掉，重新打开项目

 * vscode调试时显示 配置的类型“chrome”不受支持

 > 安装vscode插件 Debugger for Chrome

 * win10下npm安裝不上tslint怎么办

 > 使用全局安装 npm install tslint -g