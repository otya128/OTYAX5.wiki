# Input Method API
とりあえずローマ字変換とKNJTABLEを使っただけの軽量単漢字変換を実装

## API

|Function|Description|
|---|---|
|NewIM KEYHANDLER$ OUT IM,ERR|IMを作成|
|SendIMKey IM,KEY$|KEY$を送信|
## KeyHandler
`DEF handler IM,KEY`
KEYを受け取る

## Sample

```BAS
DEF TESTIM_KEY IM,KEY
 SendIMKey IM,CHR$(KEY)
END
DEF I_TESTIM
 VAR IM,ERR
 NewIM "TESTIM_KEY" OUT IM,ERR
 IF ERR THEN
  ExitProcess 1
  RETURN
 ENDIF
END
DEF L_TESTIM
END
```

キーを受け取って返すだけのIM