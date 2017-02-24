## [iOS] fixed bug
现象: Modal 中使用 input, 当 input focus 时 Modal 位置错位。  
原因: iOS position fixed元素在键盘唤起时，fixed 将会失效，这时如果屏幕高度大于一屏，fixed 元素也会跟着主体内容滚动。

#### 解决方法
把会产生屏幕滚动的内容单独放到一个`postion`为`absolute`的元素 A 内, 使之在固定的容器 A 元素内滚动。fixed 元素放到容器 A 之外。示例代码：
```html
<div className="A">
 // 可能发生滚动的内容
</div>
<!-- 注意：fixed 元素如果放在滚动容器里，会出现在滚动时消失，滚动结束又出现的问题。
 另外，fixed 元素如果在页面底部，页面拖到底再向上拖动时，fixed 元素会被空白遮挡 
 (详细 https://github.com/ant-design/ant-design-mobile/issues/307) ，
 解决方法是将 fixed 改变为`position: absolute` -->
<div className="fixed-ele"></div>
```
```css
.A {
   /* A绝对定位，进行内部滚动 */
   position: absolute;
   top: 0;
   bottom: 0;
   width: 100%;
   /* 使之可以滚动 */
   overflow-y: scroll;
   /* 为了页面滚动流畅 */
   -webkit-overflow-scrolling: touch;
}
```

## [Web] Icon显示不正常/字体加载失败

现象: 各种Icon显示不正常，console里有字体请求的报错。   
原因: 某些域名请求被Bock: [ref](https://github.com/ant-design/ant-design/issues/1070)

#### 解决方法
本地部署iconfont文件, 参考： https://github.com/ant-design/antd-init/tree/master/examples/local-iconfont

## [Web] css transform with fixed element

现象：当元素设置 “position: fixed” 时，其父元素有 css transform 属性时，fixed 失效   
原因：这是浏览器正常渲染机制，[详细见此](http://stackoverflow.com/questions/35596475/position-fixed-not-woking-when-parent-has-the-transform-css-property)

影响组件 Tabs , 解决办法：[参考此处](https://github.com/ant-design/ant-design-mobile/issues/677)，
animate 设置为 false 或动画结束后把 transform 设回 none .