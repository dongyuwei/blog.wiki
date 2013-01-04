Bootstrap 使用:empty这个伪类来解决badge内容为空时不收缩bug：[Collapse labels/badges](https://github.com/twitter/bootstrap/issues/5775)
```
.label:empty,
.badge:empty {
  display: none;
}
```
另外可参考文档 ： http://www.quirksmode.org/css/empty.html