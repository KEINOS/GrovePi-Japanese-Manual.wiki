参考文献： http://www.dexterindustries.com/GrovePi/programming/grovepi-protocol-adding-custom-sensors/

***

GrovePi+とRaspberryPiの通信の主な流れとしては、RaspberryPiからI2Cを通してGrovePiにコマンドを送り、GrovePiからのレスポンスがあるまで待機します。
GrovePiは指示されたコマンドに沿って接続されたモジュール（センサー類）などからのデータを読み取り、その結果を返します。



