[back](./home)
# テンプレ
複数のリストに対して、概要だけを表示しておき、クリックするとさらに詳細が表示される。
このときに他の項目が開かれていると概要だけに戻る。

# good points
* 画像とかも隠せるので、１つ１つの項目の情報量は自由自在。
* API仕様とかはこの表記方法もあるんじゃないかと思う。

# bad points
* リストだから、レベル感の統一とかは必要だろう。
* 同時に複数の項目の詳細を見たい、とかいうときは、必ず手動で閉じるようにするとか、応用はありそう。

## html
```html
<ul class="accordion">
  <li>
    <h2>hoge</h2>
      <div class="content">
        <p>hogehoge</p>
      </div>
  </li>
  <li>
    <h2>fuga</h2>
      <div class="content">
        <p>fugafuga</p>
      </div>
  </li>
  <li>
    <h2>piyo</h2>
      <div class="content">
        <p>piyopiyo</p>
      </div>
  </li>
  <li>
    <h2>poyo</h2>
      <div class="content">
        <p>poyopoyo</p>
      </div>
  </li>
</ul>
```

## css
```css
.accordion > li {
    cursor: pointer;
    margin: 0 0 5px 0;
    padding: 25px 10px;
    border-radius: 5px;
    background-color: #ededed;
    background-image: url(../images/arrow-down.png);
    background-position: bottom center;
    background-repeat: no-repeat;
}

.accordion > li:hover {
    background-color: #ddd;
}

.accordion > li > h2 {
    font-weight: normal;
}

.accordion > li .content {
    display: none;
}

.accordion > li.expanded {
    background-color: #ddd;
    background-image: url(../images/arrow-up.png);
}

.accordion > li.expanded > h2 {
    font-weight: bold;
}

.accordion > li.expanded .content {
    margin: 10px 0 0 0;
    padding: 10px 0 0 0 ;
    border-top: solid 1px #fff;
}
```

## jquery
classをトグルに入れ替えて、expandedを付与・はく奪。
他の項目を閉じたいときは、兄弟リストを閉じるためにsiblings()で参照して、expandedをはく奪する。
```javascript
/* global $ */
$(function(){
    $('.accordion')
    .on('click', 'li', function(){
        var $this = $(this);
        $(this)
        .toggleClass('expanded')
        .children('.content')
        .slideToggle('fast')
        .end()
        .siblings()
        .removeClass('expanded')
        .children('.content')
        .slideUp('fast');
    })
})
```
[back](./home)