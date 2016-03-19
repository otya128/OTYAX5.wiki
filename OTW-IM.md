# Input Method API
とりあえずローマ字変換とKNJTABLEを使っただけの軽量単漢字変換を実装

## API

|Function|Description|
|---|---|
|NewIM KEYHANDLER$ OUT IM,ERR|IMを作成|
|SendIMKey IM,KEY$|KEY$を送信|
## KeyHandler
DEF handler IM,KEY

KEYを受け取る

SendIMKey