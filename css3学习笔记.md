
+ IE7及以上支持

### * 属性选择器

> E[attr] 只使用属性名， 但没有确定任何属性值。

```
  <p data-Type="box"></p>
  <style>
    p[data-Type]{
      width: 300px;
      height: 100px;
      background: #f00;
    }
  </style>
```



> E[type="text"]指定属性名，并指定了该属性的属性值。

```
<a attr="text"></p>
<p attr="box"></p>
<style>
p[attr="box"]{
    width: 100px;
    height: 100px;
    background: #f00;
}
</style>
```



> E[attr~="value"]指定属性名，并且具有属性值，此属性值是一个词列表，并且以空格隔开，其中词列表中包含了一个value词，而且等号前面的“〜”不能不写。

```
  <p data-Type="text"></p>
  <p data-Type="text box"></p>
  <style>
    p[data-Type~="box"]{
      width: 300px;
      height: 100px;
      background: #f00;
    }
  </style>
```



> lE[attr^="value"]指定了属性名，并且有属性值，属性值是以value开头的。

```
  <p data-Type="text"></p>
  <p data-Type="text box"></p>
  <style>
    p[data-Type^="text"]{
      width: 300px;
      height: 100px;
      background: #f00;
    }
  </style>
```



> lE[attr$="value"]指定了属性名，并且有属性值，而且属性值是以value结束的。

```
  <p data-Type="text"></p>
  <p data-Type="text box"></p>
  <style>
    p[data-Type$="box"]{
      width: 300px;
      height: 100px;
      background: #f00;
    }
  </style>
```



> lE[attr*="value"]指定了属性名，并且有属性值，而且属值中包含了value。

```
  <p data-Type="text"></p>
  <p data-Type="text box lc"></p>
  <style>
    p[data-Type*="box"]{
      width: 300px;
      height: 100px;
      background: #f00;
    }
  </style>
```



> lE[attr|="value"]指定了属性名，并且属性值是value或者以“value-”开头的值（比如说zh-cn）。











### * 结构选择器



### * 伪类选择器



### * 文字新增属性