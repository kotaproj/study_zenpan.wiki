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

# 使い方例

## GPIO - OUTPUT

```
import pigpio
import time

# LEDのピン設定
PIN_LED = 16

def main():
    # 初期化
    pi = pigpio.pi()
    pin = PIN_LED
    pi.set_mode(pin, pigpio.OUTPUT)

    # Lチカ
    try:
        for logic in [1, 0] * 5:
            pi.write(pin, logic)
            time.sleep(0.5)
    except KeyboardInterrupt:
        print("stop")

    # 片づけ
    pi.set_mode(pin, pigpio.INPUT)
    pi.stop()
    return

if __name__ == "__main__":
    main()
```

## GPIO - INPUT

```
import pigpio
import time

# SWのピン設定
# REDスイッチ	5(29)
PIN_SW = 5

def main():
    # 初期化
    pi = pigpio.pi()
    pin = PIN_SW
    pi.set_mode(pin, pigpio.INPUT)
    pi.set_pull_up_down(pin, pigpio.PUD_UP)

    # スイッチ
    try:
        print("")
        for _ in range(20):
            print("pin - jouhou", pi.read(pin))
            time.sleep(0.5)
    except KeyboardInterrupt:
        print("stop")

    # 片づけ
    pi.set_mode(pin, pigpio.INPUT)
    pi.stop()
    return

if __name__ == "__main__":
    main()
```



