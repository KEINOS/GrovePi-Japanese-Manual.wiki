# RaspbianのNode.jsの再インストールとnpmのインストール

Raspbianには標準でNode.jsがインストールされており、`node`コマンドも使えるのですが、バージョンが古く`sudo apt-get install nodejs`や
`sudo apt-get update`を行ってもバージョンがv7.0.0（2016/11/13現在のバージョン）より古いままの場合があります。

また、クライアント・ブラウザとWebsocket通信を行う時に必要なwebsocket.ioのインストールにも必要な`npm`も一緒にインストールします。

## バージョン確認方法
>  pi@raspberrypi:~ $ node -v
>  v7.0.0

## インストール方法
　　　　> sudo apt-get install -y nodejs npm
　　　　> sudo npm cache clean
　　　　> sudo npm install n -g
　　　　> sudo n stable

## RaspberryPiのCPU温度を取得する
    > pi@raspberrypi:~ $ vcgencmd measure_temp
    > temp=42.8'C

＊ 参考： http://qiita.com/seibe/items/36cef7df85fe2cefa3ea
* 参考： http://parashuto.com/rriver/tools/updating-node-js-and-npm
* 参考： http://qiita.com/setouchi/items/437e4b62e4210871496f
