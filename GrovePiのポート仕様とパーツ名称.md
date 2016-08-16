参考元:http://www.dexterindustries.com/GrovePi/engineering/port-description/

<img src="http://32414320wji53mwwch1u68ce.wpengine.netdna-cdn.com/wp-content/uploads/2013/10/GrovePi-Port-description.jpg" width="49%">
<img src="http://32414320wji53mwwch1u68ce.wpengine.netdna-cdn.com/wp-content/uploads/2014/07/desc1.jpg" width="49%">

## I2Cポート
Groveモジュールのうち、I2C通信に対応したモジュールに使います。加速度センサーやOLED（有機EL）など。

これらのポートに接続されたモジュールにあるセンサー類へはRaspberryPiからI2Cで直接読みとるか、GrovePi経由でデータを取得することができます。

## アナログ・ポート
* Groveモジュールのうち、主にアナログ・データを出力するモジュールに使います。温度センサーやボリュームなど。アナログ・データであり、アナログ信号でないことに注意。
* これらのポートに接続されたモジュールにあるセンサー類へは、RaspberryPiからコマンドをGrovePi+に送ることで取得できます。
* 取得するデータの範囲は： 0-1023（10ビット）です。
* 後述するソケットの割り当て変更により、デジタル・ポートとしても使えます。

## デジタル・ポート
* Groveモジュールのうち、主にデジタル・データの入力もしくは出力を行うモジュールに使います。超音波距離測定やボタンなど。
* これらのポートに接続されたモジュールにあるセンサー類へは、RaspberryPiからコマンドをGrovePi+に送ることで、データを出力・取得できます。
* 取得・出力するデータの範囲は： 1か0 （D３、D5,D6のポートに限りPWMに対応、つまり analogWrite関数で0-255の8ビットを送れますが、analogRead関数では読み込めません。）

## RaspberryPi シリアルポート
RaspberruPiとのシリアル通信（シリアルI/O接続）を行うためのポートです。

逆にシリアル通信に対応したGroveモジュールを接続すると、RaspberryPiから直接利用できます。

## GrovePi シリアルポート
GrovePiとのシリアル通信（シリアルI/O接続）を行うためのポートです。

シリアル通信に対応したGroveモジュールを接続した場合、GrovePi経由でないと利用できません。

