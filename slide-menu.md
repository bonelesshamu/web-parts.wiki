[back](./home)
# スライドメニュー
一部分だけを表示しておき、そこをクリックすると全体が出てくるようなギミック。  
下の例では、ヘッダ。

# good points
* 省スペース化が図れる
* 動的に動くのでちょっとかっこいい

# bad points
* 動く方向が違うと、結構違和感がある

## html
```html
<div class="wrapper-headerinfo">
  <div class="headerinfo">
    <div class="headerinfo-contents clear">
      <p>内容</p>
    </div>
  </div>
</div>

<div class="wrapper-header">
  <div class="header">
    <div class="nav-info">
      <a href="#">ACCESS</a>
    </div>
  </div>
</div>
```

## css
```css
.wrapper-headerinfo {
	display: none;
}
.headerinfo {
	margin: 0 auto;
	max-width: 960px;
}
.headerinfo-contents {
	padding: 20px 4.1666666%;/* 4.1666666%（40px/960px） */
}
.wrapper-header {
	border-top: solid 6px #000;
}
.header {
	margin: 0 auto;
	max-width: 960px;
}
.header .nav-info {
	position: relative;
	height: 45px;
}
.header .nav-info a {
	display: block;
	padding: 5px 0 0 0;
	width: 90px;
	height: 40px;
	background: #000;
	border-radius: 0 0 45px 45px;
	color: #fff;
	text-align: center;
	font-size: 0.8em;
	position: absolute;
	right: 4.1666666%;/* 4.1666666%（40px/960px） */
}
.header .nav-info a:hover {
	color: #ddd;
}
.header .nav-info a:active {
	color: #bbb;
}
```

## jquery
一番下、toggle()だと縦（デフォルト：上から下）、slideToggle()だと横（デフォルト：左から右）。

```javascript
$(function(){
  $('.nav-info')
  .on('click', function(){
    $('.wrapper-headerinfo').slideToggle();
  });
});
```
[back](./home)