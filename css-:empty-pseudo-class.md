Bootstrap 使用:empty这个伪类来实现label和badge内容为空时自动隐藏功能：[Collapse labels/badges](https://github.com/twitter/bootstrap/issues/5775)
```
.label:empty,
.badge:empty {
  display: none;
}
```
另外可参考文档 ： http://www.quirksmode.org/css/empty.html