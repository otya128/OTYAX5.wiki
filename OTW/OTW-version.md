# OTW5.0-23
**未リリース**
## 変更点
## TODO
* [ ] TextBoxExの未実装機能実装
* [ ] RichTextBoxでとりあえずまともなTextEditorとして機能させたい

# OTW5.0-22
## 変更点
* OTYFILを作り直した
* OTYFILのOpen,Delete,Renameを実装
* ファイル関連付けの実装
* ファイルをコピー出来るような実装を一応した
* EditorSelectorの実装

## TODO
* [X] OTYFILの作り直し
* [X] ファイル関連付けの実装

# OTW5.0-21
OTW-R5
## 変更点
```
 PAINTで遊んだまま未修正
 MoveWindowで間違えてOTW_DrawMapを二度呼んでいる
 TextBoxExで選択コピー貼り付け実装
 ClipBook Viewer追加
 LauncherでListBoxを使用し、リサイズにも対応
 ListBoxがリサイズに対応
```
修正

+ AddMenuItemSeparator MENU実装
+ メニューで特定条件の時選択されても描画が更新されなかった問題を修正
+ メニューの外見を立体的にした
+ 影付きウィンドウを実装(OTW_ENABLE_SHADOW)
 + SetWindowOption("ENABLE_SHADOW",TRUE)実装したい
  + CALL "WinOptSet"+"ENABLE_SHADOW",TRUEのような実装
+ コンテキストメニューの実装
+ スクロールバーで稀に0除算エラーが出る問題をとりあえず修正
+ スクロールバーのサイズを変更するとはみ出た場合は自動で修正されるようになった

|関数|説明|
|---|---|
|ShowContextMenu MENU,WND|コンテキストメニューを表示|
## マウスイベントの変更点
LMouseUPイベントがアクティブウィンドウではなくマウス下にあるウィンドウに対して送られるようになった
前のようにするにはSetCapture(WND)をする必要がある
# OTW5.0-20
## 変更点
タスクバー(TSKBAR)をとりあえず見た目だけ作った
NewMenuでメニューを割り当てられない時にエラーMENU_NOALLOCを出すように
### 追加しかけ
+ DROPDOWNLIST

## 追加
|関数|説明|
|---|---|
|ShowWindow(WND)||
|HideWindow(WND)||
```
 OTW5.0-1E
 TODO:
 SetWindowVisible WND,FLG
 GetWindowVisible(WND)
```

忘れている

|関数|説明|
|---|---|
|GetBackColor()|色コード|
|SetButtonAlignLeft WND||
|SetButtonAlignRight WND||
|SetButtonAlignCenter WND||
## バグ
PAINTで遊んだまま未修正
MoveWindowで間違えてOTW_DrawMapを二度呼んでいる
# OTW5.0-1F
## 変更点
OTYDOCのバグ修正
斜体描画をさらに高速化,向きを修正
描画の始点を変更可能にする準備
## 追加
GCOPYWindow
# OTW5.0-1E
放置してたら結構バージョン進んでた
## 変更点
OTYDOCのバグ修正

OTYDOCがまともに使えるようになった

GetWindowX(WND)	

GetWindowY(WND)

が絶対座標を返していた問題を修正

常に非表示のウィンドウが生成可能に
## 追加
NumUpDownコントロール(spin box,spinner)
WindowHideFlag()
WindowHideStyle()
TODO:
SetWindowVisible WND,FLG
GetWindowVisible(WND)
# OTW5.0-19
## 追加
+ メニュー
+ ウィンドウグループ
+ ダイアログ
+ ControlCreateHandler

### Menu
|関数|説明|
|---|---|
|NewMenu OUT MENU,E||
|SetMenuBar WND,MENU|未実装|
|ShowMenu MENU,WND|未実装,引数の順番が定まっていない|
|GetWindowMenu(WND)||
|AddMenuItem MENU,STR$,IVAR||
|AddMenuItemSeparator MENU||
|CheckMenu(MENU)||
|NewTopLevelMenuWindow CTL,NAME$,WIDTH,HEIGHT OUT WND,ERR||
### Window Group
|関数|説明|
|---|---|
|JoinWindowGroup(WND,WND2)||
|LeaveWindowGroup WND|未実装|
|GetWindowGroupOwner(WND)||
### Dialog
|関数|説明|
|---|---|
|NewDialogBox(CTL,NAME$,WIDTH,HEIGHT,OWNER,FLAG)||
|NewModalDialogBox(CTL,NAME$,WIDTH,HEIGHT,OWNER)||
|NewModelessDialogBox(CTL,NAME$,WIDTH,HEIGHT,OWNER)||
### Event
|関数|説明|
|---|---|
|SetControlCreateHandler(CTL,HANDLER$)||
## 修正
ウィンドウの座標が-の時にエラーが出るのを不完全に修正(子ウィンドウを所持しているとエラー)
# OTW5.0-18
## 追加
OTYFILにスクロールバーを追加

|関数|説明|
|---|---|
|GetVScrollBarControl()|縦スクロールバーコントロールを取得|
|NewVScrollBar PARENT,SIZ OUT WND,E||
|SetScrollBarSize WND,SIZ||
|SetScrollBarPostion WND,POS|->Position| 
|GetWindowX(WND)||
|GetWindowY(WND)||
|GetNextWindow(WND)||
|GetPrevWindow(WND)||
|GetParentWindow(WND)||
|GetChildWindow(WND)||

### WindowOP
ウィンドウに対しての操作を効率化する
子ウィンドウを一々削除していたら再描画リクエストが一々確認されたりして非常に遅い
それをEndWindowOPでまとめてやる

|関数|説明|
|---|---|
|BeginWindowOP(WND)||
|EndWindowOP(WND)||
|MoveWindow2(WND,X,Y)|->MoveWindowOP(WND,X,Y)|
## ToDo
+ OTYFILでファイルを開けるように
+ 横スクロールバー
+ スクロールバーの移動をボタン以外で出来るように
+ MOUSEMOVEでの移動が範囲外でもクリックしている場合は取得出来るように
+ メニューの実装