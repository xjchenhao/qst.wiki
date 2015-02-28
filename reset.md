> 本模块提供局部初始化样式

##常用的几个函数

###$global-reset()
对浏览器自带的样式进行初始化。
> 与normalize模块`$global-normalize()`函数初始化的区别：

> * `$global-normalize()`统一了所有浏览器的样式表现，比如：给h1样式统一了font-size、margin;给figure统一了margin样式；等等。但它并不会去初始化ul、li的内外边距。
> * `$global-reset()`是对各种标签进行初始化，初始化了font-size、margin、padding等等
> * `$global-normalize()`适合在正文排版时使用，`$global-reset()`更适合用来做网页初始化。

###$reset-box-model()
对标签进行初始化内外边距以及边框，比如input标签等
```
div{
  $reset-box-model();
}
/*编译后*/
div{
  padding: 0;
  margin: 0;
  border: 0;
}
```

##其它函数

###$reset-focus()
可去除input、textarea的焦点边框
```
div{
  $reset-focus();
}
/*编译后*/
div{
  outline: 0;
}
```