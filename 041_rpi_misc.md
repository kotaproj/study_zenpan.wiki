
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
