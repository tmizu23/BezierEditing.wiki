BezierEditing はベジエ曲線でフィチャーを作成、編集できるQGISプラグインです。


![BezierEditing](images/BezierEditing.png)


# 使い方
以下のツールがあります。  
![tools button](images/tools.png)


- 編集ツール  
ベジエ曲線を作成します。アンカーとハンドルで操作します。

- フリーハンドツール  
フリーハンドでベジエ曲線を作成します。

- 分割ツール  
ベジエ曲線を分割します。

- 結合ツール  
ベジエ曲線を結合します。

- ハンドル表示切替ツール  
ハンドルの表示、非表示を切り替えます。 

- アンドゥ  
ベジエ曲線の編集をやり直します。

## ![](images/beziericon.svg) 編集ツール

### ベジエ曲線の作成
![](images/editing.gif)

1. レイヤを編集モードにして、編集ツールを選択します。
2. クリックするとアンカーが追加されます。ドラッグすると、同時にハンドルも引き出せます。
3. アンカーをドラッグするとアンカーを移動できます。
4. ハンドル表示切替ツールでハンドルを表示できます。
5. ハンドルをドラッグするとベジエ曲線の形状が変わります。
6. 右クリックで、編集を確定します。

### ベジエ曲線の編集
![](images/editing_modify.gif)

1. フィーチャーを右クリックして、ベジエ編集モードにします。
    > ベジエ曲線の編集は、BezierEditingで作成したフィーチャーに限ります。 
2. 以下の操作で編集します。  
    - ![](images/anchor.svg) アンカーの追加 [クリック]
    - ![](images/handle.svg) アンカーの移動 [ドラッグ]
    - ![](images/anchor_add.svg) アンカーの挿入 [alt + クリック]
    - ![](images/anchor_del.svg) アンカーの削除 [shift + クリック]  
    - ![](images/anchor.svg) アンカー上に別のアンカーを追加 [ctrl + クリック]
    - ![](images/handle.svg) ハンドルの移動 [ドラッグ]
    - ![](images/handle_add.svg) ハンドルをアンカーから引き出す [alt + ドラッグ]
    - ![](images/handle_del.svg) ハンドルの削除 [shift + クリック]
    - 始点を逆にする [始点のアンカーを右クリック]

3. 右クリックで、編集を確定します。  
  
## ![](images/freehandicon.svg) フリーハンドツール
Create and Edit a Bezier curve by drawing line.
![](images/feehand_editing_tool.png)

### Drawing new line
1. Drawing  
Drag on the map canvas as you like.  
If you use the touch pen, you can draw well.  
In the case of point layer, click to add a point.

2. Finish Bezier editing  
Right click and enter attributes.

### Modify bezier line
1. Start Bezier editing  
Right click on the feature.

2. Modify  
Start drawing near the part you want to modify.

3. Finish Bezier editing  
Right click and enter attributes.

## ![](images/spliticon.svg) 分割ツール
Split the Bezier curve.

1. Start Bezier editing  
Right click on the feature.

2. Split  
Click the Bezier curve where you want to split.

## ![](images/unspliticon.svg) 結合ツール
Unsplit the selected two Bezier curves.  
If the end points are separated, they will be connected by a straight line 

1. Selection  
Click the feature or Drag the area. The qgis selection tool also is valid.

2. Unsplit  
Right click

## ![](images/showhandleicon.svg) ハンドル表示切替ツール
Toggle the display of the handles of the Bezier curve. 


## ![](images/undoicon.svg) アンドゥ
Undo the editing of the Bezier curve.

## レイヤとプロジェクトの設定
- ポイント、ライン、ポリゴンレイヤを使用できます。
- レイヤを編集モードにすると、プラグインがアクティブになります。
- プロジェクトの座標系には、緯度経度以外を設定してください。
- レイヤの座標系には、制限はありません。
- QGISのスナップ機能も有効なので、必要であれば設定してください。

## 注意事項
Features created with other tools can not be converted to Bezier curves. Also, features that have been edited by other tools can not be correctly converted to Bezier curves.