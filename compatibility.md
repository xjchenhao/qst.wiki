> 提供基础的兼容性封装。

##$inline-block()
让元素表现为 `display: inline-block` 的状态，IE 6/7 下通过 `zoom: 1` 模拟(基础变量 `$support-old-ie` 为true才生成ie6/7兼容)。

```
span{
  $inline-block();
}
/*编译后*/
span{
  display: inline-block;
  *display: inline;
  *zoom: 1;
}
```

##$box-sizing()
设定盒模型的计算方式，例如：`border-box` / `padding-box` / `content-box`。

```
div{
  $box-sizing(border-box);
}
/*编译后*/
div{
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}
```

##$placeholder()
设定文本输入框占位符的颜色，不支持IE 9及以下。如果未传参进去，color的默认值为基础变量 `$default-input-placeholder-color`。

```
div{
  $placeholder(#999)
}
/*编译后*/
div:-moz-placeholder {
  color: #999;
}
div::-moz-placeholder {
  color: #999;
}
div::-webkit-input-placeholder {
  color: #999;
}
div:-ms-input-placeholder {
  color: #999;
}
```

##$user-select()
设定处理选区的方式。`user-select` 目前没有出现在任何 W3C 官方的规范中，浏览器厂商的实现可能会有细节上的差异，目前不建议使用除 `text` 和 `none` 以外的任何值。

```
div{
  $user-select(none);
}
/*编译后*/
div{
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}
```

##$opacity()
设置元素透明度。取值范围 `0` - `100` (默认值为100)

```
div{
  $opacity(30);
}
/*编译后*/
div {
  opacity: 0.3;
  filter: alpha(opacity=30);
}
```

##$border-radius()
设置圆角。默认值为基础变量 `$default-border-radius`。

> 还提供了`$border-top-left-radius()` \ `$border-top-right-radius()` \ `$border-bottom-right-radius()` \ `$border-bottom-left-radius()` \ `$border-top-radius()` \ `$border-right-radius()` \ `$border-bottom-radius()` \ `$border-left-radius()` ，与之同理。

```
div{
  $border-radius(30px 0)
}
/*编译后*/
div {
  -webkit-border-radius: 30px 0;
  -moz-border-radius: 30px 0;
  border-radius: 30px 0;
}
```

