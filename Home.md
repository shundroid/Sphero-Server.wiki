Welcome to the Sphero-Server wiki!  
## 概要
- Bluetooth非対応デバイスでも、Spheroを操作したい！(fx0, flame, CHIRIMEN)とか
- ネットワーク環境が必要
- ServerになるPCは、Bluetoothが必要。
  
## 仕組み
デバイス - (WebSocket) - node.js サーバー - (Bluetooth) - Sphero

## WebSocket コマンドについて
[WebSocket コマンド](https://github.com/shundroid/Sphero-Server/wiki/WebSocket-コマンド/)を参照。

## 問題点
- 通信で多少のラグが発生する
    - Bluetooth 通信だけでもラグができるのでは