
 * VsCode得资源管理器下目录下有好多meta文件

 > meta 文件是Creator 编辑器在导入资源文件（asset）时创建的,用于记录引擎使用该资源时所需的数据.每个资源文件/文件夹都在成功导入到 assets 中之后,都会生成一个对应的 meta 文件.是Creator自己管理的,不需要我们修改,在VsCode中可以隐藏掉.打开文件-首选项-设置编辑-用户设置
添加到files.exclude设置项中.

```    
  "files.exclude": {
        "**/*.meta": true} 
```

 * VsCode加注释说明,会自动把参数提出来

 > 先/，然后shift + **

```    
    /**
     * 
     * @param 
     */
```

 * Creator关闭FPS调试面板

 >```cc.director.setDisplayStats(false);```

 * 代码创建控件

 >先创建逻辑节点Node,然后添加组件
 ```
    var node = new cc.Node("theText");
    var label = node.addComponent(cc.Label);
 ```

 * 搜索忽略配置

 ```
      "search.exclude": {
        "**/node_modules": true,
        "**/bower_components": true,
        "build/": true,
        "temp/*.*": true,
        "**/library/*.*": true,
        "**/*.anim": true
    }
 ```




