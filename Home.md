[:us:](https://github.com/ryotako/igor-resize) :jp:

# igor-resize

resize.ipfはメニューバーからのグラフのサイズ変更を可能にします．

### 機能
- 最前面のグラフのサイズの変更
- 使用したサイズの記録と再利用 (メニューの`>>`で始まる項目)
- 最前面のグラフのサイズの取得

### オプション

resize.ipf ファイルを直接編集することなく，このプロシージャの機能を変更できます．
プロシージャウィンドウに以下のように記述してください．

```
#include "resize"
override strconstant Resize_Menu      = "Graph;-" // メニューの項目名 (;- は区切り線を意味します)
override strconstant Resize_Range     = "6;7;8;9" // メニューに表示する項目(サイズ)
override constant Resize_ReuseSetting = 5         // 記録するサイズ変更履歴 (メニューの>>で始まる項目の数)
```

### Screenshot

![Screenshot](https://github.com/ryotako/igor-resize/blob/master/demo.png)
