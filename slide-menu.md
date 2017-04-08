# スライドメニュー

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
```

## jquery
```javascript
$(function(){
  $('.nav-info')
  .on('click', function(){
    $('.wrapper-headerinfo').toggle();
  });
});
```
