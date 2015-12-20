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

## アドオンを使ってやる方法もある
- こちらのやり方だとラグが大きくなる
- アドオンでやるとブラウザ互換が大きくなる。このやり方だとWebSocket対応ブラウザならどれでもできる。

> クライアント側は、Internet Explorer 10（含むモバイル）、Mozilla Firefox 6 (Firefox for Mobile 7)、Google Chrome 4 (含むモバイル)、Safari 5 (含むiOS 4.2以降)、Opera 12.10（含むモバイル）、Android 4.4、BlackBerry 7 (要設定)で実装されている。