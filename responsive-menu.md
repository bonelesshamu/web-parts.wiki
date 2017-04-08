[back](./home)
# レスポンシブメニュー
画面サイズの異なる様々な機器に対応するようなメニュー。

# good points
* CSSで変更ということは、HTML/JavaScript側は、画面サイズをあまり気にする必要がない。

# bad points
* CSSで画面サイズの条件分岐をしているだけなので、結局実装者としては挙動の変わる画面サイズを書く必要はある。
* ということは、画面サイズが変わったときの挙動の試験は実装者がすべて責任を持つ。
* ここまで抽象化してくれるライブラリがあるといいのだけれど。
* CSS側とHTML/JavaScirpt側の実装者が違う場合、画面サイズごとにどういう画面イメージ・操作なのか共有が必要。

## html
メニューが表示／非表示の対象。
ちなみにhref="#"はページ先頭への遷移らしい。

```html
<div class="wrapper-nav-global">
  <div class="menubtn"><a href="#">MENU</a></div>
  <ul class="nav-global clear">
    <li><a href="#">ABOUT</a></li>
    <li><a href="#">GROW</a></li>
    <li><a href="#">PLAN</a></li>
    <li><a href="#">SHARE</a></li>
    <li><a href="#">CONTACT</a></li>
  </ul>
</div>
```

## css
画面サイズが大きいときを普通とすると、そちら側で.menubtnを非表示にする。
@media screen and (max-width:600px)で、小さい画面サイズのときは.menubtnを表示にする。
あとは、画面サイズを感知してブラウザで勝手にレンダリングしてくれる。

```css
.wrapper-nav-global {
	background: #fff;
	border-bottom: solid 2px #000;
}
.menubtn {
	display: none;
}
.nav-global {
	margin: 0 auto;
	max-width: 960px;
	display: block;
}

@media screen and (max-width:600px) {
/* nav-global */
  .nav-global li {
     float: none;
     width: 100%;
     text-align: left;
  }
  .nav-global li a {
     padding: 10px 0 10px 15px;
     border-right: none;
     border-top: solid 1px #dedede;
  }
  .nav-global li a:hover {
     padding: 10px 0 10px 10px;
     border-bottom: none;
     border-left: solid 5px #8ac2d0;
  }
  .menubtn {
     display: block;
  }
  .menubtn a {
     display: block;
     padding: 10px 0;
     background: #ededed;
     color: #8ac2d0;
     font-weight: bold;
     text-align: center;
  }
  .menubtn a:hover {
     background: #ddd;
  }
  .menubtn a:active {
     background: #bbb;
  }
  .nav-global {
     display: none;
  }
}
```

## jquery
レスポンシブだけだと別にjqueryはいらない。
小さい画面サイズのときだけ表示されるメニューボタンに対する処理を書いているだけで、
slideToggleでメニューがアニメで出てくるように。

```javascript
$(function(){
  $(window)
  .on('resize', function(){
    var $nav = $('.nav-global');
    var listFloat = $nav.find('li').css('float');
    if(listFloat == 'none'){
      $nav.css('display', 'none');
    } else {
      $nav.css('display', 'block');
    }
  });
	
  $('.menubtn > a')
  .on('click',function(){
    $('.nav-global').slideToggle();
  });
});
```
[back](./home)