参考文献： http://www.dexterindustries.com/GrovePi/programming/grovepi-protocol-adding-custom-sensors/

***

## RaspberryPiからGrovePiを制御するための仕組みについて

GrovePi+（以下GrovePi）とRaspberryPiの通信のやり取りは、基本的にRaspberryPiからGrovePiに単純なコマンドを送り、GrovePiは受け取ったコマンドを実行後、次の指示があるまで待機するという動きを繰り返します。

この時のコマンドの送り方ですが、RaspberryPiからGPIOコネクタで接続したGrovePiに[I2C](https://ja.wikipedia.org/wiki/I2C)というシリアル通信方法でGrovePi内のメモリにデータを書き込み、GrovePiに指示を与えます。GrovePiは、この書き込を検知すると、その内容を実行し、また次の指示があるまで待機します。

これらの動作やプロトコルの仕様をさらに理解するために、Grove超音波センサー（距離測定モジュール）を例題に具体的にどのような通信が行われているかを説明します。

下記Pythonコードは、GrovePiのデジタル・ポート（D4）に接続された超音波センサーの値を読み取り、センサーから障害物までの距離を表示するコード（スクリプト）です。

    from grovepi import *
    # similar to loop() of Arduino
    pin = 4
    while True:
            print ultrasonicRead( pin )

このコードでは、ultrasonicRead()関数を呼び出し、センサーが検知した距離をセンチメートルで受け取り、表示するという動作を繰り返しています。

1. ultrasonicRead()関数は、GrovePi.py内で定義されており、上記ではスクリプト内で使えるように１行目でインポートされています。

2. ultrasonicRead()関数が呼び出されると、関数はまず引数で指定されたピン番号（ポート番号）を元に5バイトのデータを作成します。これがセンサーの値を取得を指示するコマンドになります。

3. 作成された指示コマンドをGrovePi+側に送ると、GrovePi+はセンサーの値を読み込み、次の指示があるまで待機します。

4. RaspberryPi側は、上記の取得の指示を行うと、0.2秒待機します。

5. 次に、取得したデータの読み取りを行うため、同様に5バイトのデータを作成し、GrovePi+側に送信（指示）します。

6. 指示コマンドを受け取ったGrovePiは、上記の3で取得したデータをRaspberryPi側に返します。

7. RaspberryPi側はデータを受け取り、呼び出し元のultrasonicRead()関数にデータを渡し、関数はその結果を返します。







