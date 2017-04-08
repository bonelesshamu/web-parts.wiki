[back](./home)
# タブコンテンツ
タブで切り替えるコンテンツ。

# good points
* ページ遷移せずクライアントで動作が閉じるので、処理が速い。
* 書けるとかっこいい。

# bad points
* 実装上はタブのコンテンツの中に書くことになるので、構造が複雑化する。

## html
これはコンテンツが簡単な単語だが、この中身が複雑だと、入れ子が複雑化しそう。
他ファイルへの参照とかがたとえ可能だとしても、読みにくいし。

```html
<div class="tab">
  <ul class="tab-menu clear">
    <li class="selected"><a href="#" data-tabid="1">Tip1</a></li>
    <li><a href="#" data-tabid="2">Tip2</a></li>
    <li><a href="#" data-tabid="3">Tip3</a></li>
    <div class="tab-contents">
      <div data-contentid="1">
        <h3>hoge</h3>
      </div>
      <div class="hidden" data-contentid="2">
        <h3>fuga</h3>
      </div>
      <div class="hidden" data-contentid="3">
        <h3>heyo</h3>
      </div>
    </div>
  </ul>
</div>
```

## css
paddingで内容がコンテンツの位置に表示されるようにする。

```css
.tab-menu {
	border-bottom: 6px solid #b9d5dc;
}
.tab-menu > li {
	float: left;
	margin: 0 3px 0 0;
}
.tab-menu > li > a {
	display: block;
	padding: 8px 20px 4px 20px;
	background: #bbb;
	border-radius: 5px 5px 0 0;
	color: #fff;
}
.tab-menu > li > a:hover {
	background: #a2a2a2;
}
.tab-menu > li > a:active {
	background: #757575;
}
.tab-menu > li.selected > a {
	background-color: #b9d5dc;
	color: #fff;
}
.tab-contents {
	padding: 40px 2.2727272%;
	background: #ededed;
}
.tab-contents .hidden {
	display: none;
}
@media screen and (max-width:600px) {
  .tab-menu > li {
    margin: 0 2px 0 0;
  }
}
```

## jquery
```javascript
$(function(){
  $('.tab-menu')
  .on('click', 'li > a', function(event){
    event.preventDefault();
    var $this = $(this);
    $this.parent().siblings()
    .removeClass('selected')
    .end()
    .addClass('selected');

    var tabId = $this.data('tabid');
    $this.closest('.tab').find('.tab-contents').children()
    .each(function(){
      var $content = $(this);
      if($content.data('contentid') == tabId){
        $content.removeClass('hidden');
      } else {
        $content.addClass('hidden');
      }
    });
  });
});
```
[back](./home)