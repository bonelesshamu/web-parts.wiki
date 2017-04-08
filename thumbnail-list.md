[back](./home)
# サムネイル表示
画像をサムネイル表示するような方法。
サムネイルをクリックするとメイン画面として大きく表示されるまで。

# good points
* コンピュータと非構造データの親和性が高まる中、こういった表示処理の内容を１つでも知っておくことは重要。
* 非構造データは構造化されたデータよりもスペースの割にデータ量が大きいので、プレロードなどはUXに直結。

# bad points
* 下の例は全ての画像をプレロードするが、これだと当然データ数が増えると、表示完了が遅れる。
* より実用的には、固定数でプレロードし、それ以上は操作中の暇なときにダウンロードするようにしておくなどか。

## html
重要なのは、サムネイルは常にすべて表示されている＆メインは１つだけ表示の構造。
あと、サムネイル画像はメイン画像を小さくしているわけではなく、ファイルとして別物。なので、関連付けがされている。

```html
<div class="gallery">
  <div class="mainimage">
    <img src="images/photo-01.jpg">
  </div>
  <ul class="thumbnails clear">
    <li class="selected"><a href="#" data-img="images/photo-01.jpg"><img src="images/thumbnail-01.jpg"></a></li>
    <li><a href="#" data-img="images/photo-02.jpg"><img src="images/thumbnail-02.jpg"></a></li>
    <li><a href="#" data-img="images/photo-03.jpg"><img src="images/thumbnail-03.jpg"></a></li>
    <li><a href="#" data-img="images/photo-04.jpg"><img src="images/thumbnail-04.jpg"></a></li>
    <li><a href="#" data-img="images/photo-05.jpg"><img src="images/thumbnail-05.jpg"></a></li>
  </ul>
</div>
```

## css
```css
.gallery {
	width: 510px;
	margin: 0 auto;
	padding: 20px;
	background: #ededed;
	border-radius: 5px;
	line-height: 0;
}
.mainimage {
	text-align: center;
}
.mainimage > img {
	max-width: 100%;
}
.thumbnails {
	margin: 10px 0 0 0;
}
.thumbnails li {
	float: left;
	margin: 0 2px 0 0;
	border: 2px solid #ededed;
}
.thumbnails li.selected {
	border: 2px solid #8ac2d0;
}
@media screen and (max-width:600px) {
  .gallery {
    width: 96%;
    margin: 30px 0;
    padding: 20px 2%;
  }
}
```

## jquery
preloadImage()は、srcがダウンロード対象の画像である<img>要素を定義する。  
が、これはHTMLのどこにも使われないので、表示はされず、ブラウザのキャッシュに保存されるだけ。  
で、サムネイルをクリックされるときにこの画像がHTML中に表示設定に変わり、キャッシュが使われる。  
この方法じゃなくても、全てのメイン画像をHTML中で先に書いておいて、selectedなやつだけを表示するようにしても、良い。
ただ、どのみちこの方針だと、サムネイルの画像は全てプレロード対象になってしまうので、サムネイルが多いと初回表示に時間がかかる。

```javascript
$(function(){
  function preloadImage(path){
    $('<img>').attr('src', path);
  }

  $('.thumbnails').on('click', 'li > a', function(event){
    event.preventDefault();
    var $this = $(this);
    $this.parent().siblings()
    .removeClass('selected')
    .end()
    .addClass('selected');
    
    var imagePath = $this.data('img');
    $('.gallery .mainimage img').attr('src', imagePath);
  })
  .children('li').each(function(){
    var imgPath = $(this).chidren('a').data('img');
    preloadImage(imgPath);
  });
});
```
[back](./home)