按需加载bootstrap特定模块,就需要单独编译bootstrap特定模块。
比如你只对bootstrap的按钮感兴趣，只想引用按钮对应的样式，则可以新建一个less文件（`custom_button.less`）：
```
/*先引入variables.less和mixins.less，再引入buttons.less*/
@import "variables.less"; 
@import "mixins.less";

@import "buttons.less";
```
编译`lessc custom_button.less > custom_button.css `
`custom_button.css`就是你想要的样式了。