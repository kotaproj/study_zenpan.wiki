
# sambaの設定

https://qiita.com/neomi/items/645e2c7184210f989828

# pigpioモジュールを使う

https://qiita.com/yuuri23/items/597fd1a40c63627e59c2
https://www.indoorcorgielec.com/resources/raspberry-pi/python-gpio/

## pigpioをインストール

```
sudo apt install pigpio
```

## pigpioサービスの起動／登録

pigpioを使う場合は、Pythonプログラムを実行する前に、サービスを実行しておく必要があります。以下のコマンドを実行します。

```
sudo service pigpiod start
```

Raspberry Pi起動時にpigpiodを自動で立ち上げたい場合は以下を実行します。
```
sudo systemctl enable pigpiod.service
```

## シェルスクリプト経由で低電力を知る

https://qastack.jp/raspberrypi/60593/how-raspbian-detects-under-voltage

https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=147781&start=50#p972790

```
/opt/vc/bin/vcgencmd get_throttled
->
throttled=0x0
```

ビットの意味
```
0: under-voltage
1: arm frequency capped
2: currently throttled 
16: under-voltage has occurred
17: arm frequency capped has occurred
18: throttling has occurred
```

http://www.neko.ne.jp/~freewing/raspberry_pi/raspberry_pi_3_about_low_voltage_warning/

