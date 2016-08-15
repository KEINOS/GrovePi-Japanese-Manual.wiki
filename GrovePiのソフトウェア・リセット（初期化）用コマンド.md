## GrovePi+を初期化するコマンド
`> avrdude -c gpio -p m328p`

参考元：http://www.dexterindustries.com/topic/grove-pi-rst/

### 実行結果のサンプル（コマンド・ライン）

> pi@raspberrypi:~ $ avrdude -c gpio -p m328p

> avrdude: AVR device initialized and ready to accept instructions

> Reading | ################################################## | 100% 0.00s

> avrdude: Device signature = 0x1e950f

> avrdude: safemode: Fuses OK

> avrdude done.  Thank you.

### PHPからリセットする場合
> <?php

> exec( 'avrdude -c gpio -p m328p', $result );

> echo $result;

> ?>