## GrovePi+を初期化するコマンド

下記をコマンド・ライン上から実行するとGrovePi+のファーム・ウェアをリセットします。

`> avrdude -c gpio -p m328p`

参考元：http://www.dexterindustries.com/topic/grove-pi-rst/

### 実行結果のサンプル（コマンド・ライン）

> pi@raspberrypi:~ $ avrdude -c gpio -p m328p

> avrdude: AVR device initialized and ready to accept instructions

> Reading | ################################################## | 100% 0.00s

> avrdude: Device signature = 0xxxxxxx

> avrdude: safemode: Fuses OK

> avrdude done.  Thank you.

### PHPからリセットする場合
exec関数でコマンド・ラインを実行します。
> <?php

> exec( 'avrdude -c gpio -p m328p', $result );

> echo $result;

> ?>