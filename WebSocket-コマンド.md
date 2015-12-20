## What's this?
WebSocketコマンドとは、node.jsサーバーにWebSocketで送るコマンドのことです。
ここでは、そのコマンドの種類を紹介します。

## 種類
|種類|構文|概要|例|
|:--|:--|:--|:--|
|color|color:<色名>|Spheroを光らせる。色は`orb.color("<ここ>")`の色。|`color:blue`|
|roll|roll:<パワー>,<角度>|Spheroを動かす。角度は時計回り。90°で右、180°で後ろ。|`roll:60,0`|
|stop|stop:|Spheroを止める。|`stop:`|
|get:color|get:color|色を取得する。websocketで送られてくる。|`get:color`|