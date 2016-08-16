<img src="http://32414320wji53mwwch1u68ce.wpengine.netdna-cdn.com/wp-content/uploads/2013/10/GrovePi-Port-description.jpg" width="80%">
<img src="http://32414320wji53mwwch1u68ce.wpengine.netdna-cdn.com/wp-content/uploads/2014/07/desc1.jpg
" width="80%">
## I2Cポート
Groveモジュールのうち、I2C通信に対応したモジュールに使います。加速度センサーやOLED（有機EL）など。

これらのポートに接続されたモジュールにあるセンサー類へはRaspberryPiからI2Cで直接読みとるか、GrovePi経由でデータを取得することができます。

## アナログ・ポート
Groveモジュールのうち、アナログ・データを出力するモジュールに使います。温度センサーやボリュームなど。アナログ・データであり、アナログ信号でないことに注意。

これらのポートに接続されたモジュールにあるセンサー類へは、RaspberryPiからコマンドをGrovePi+に送ることで取得できます。

## デジタル・ポート
Groveモジュールのうち、デジタル・データの入力もしくは出力を行うモジュールに使います。超音波距離測定やボタンなど。

これらのポートに接続されたモジュールにあるセンサー類へは、RaspberryPiからコマンドをGrovePi+に送ることで、データを出力・取得できます。

## RaspberryPi シリアルポート
RaspberruPiとのシリアル通信（シリアルI/O接続）を行うためのポートです。

逆にシリアル通信に対応したGroveモジュールを接続すると、RaspberryPiから直接利用できます。

## GrovePi シリアルポート
GrovePiとのシリアル通信（シリアルI/O接続）を行うためのポートです。

シリアル通信に対応したGroveモジュールを接続した場合、GrovePi経由でないと利用できません。




