Safari浏览器过长折断时，即时没有设置元素上的 title 属性依然会默认显示 tooltip。

```css
.text {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

解决方法：

```css
.text::after {
  content: '';
  display: block;
}
```