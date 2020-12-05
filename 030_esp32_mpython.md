
## mqttを使う

```
from umqtt.simple import MQTTClient
import time

# Test reception e.g. with:
# mosquitto_sub -t foo_topic

SSID = "XXXXXXXXXXXXXXXXXXX"
PASS = "XXXXXXXXXXXXXXXXXXX"

def do_connect():
    
    import network
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        # wlan.connect('essid', 'password')
        wlan.connect(SSID, PASS)
        while not wlan.isconnected():
            pass
            # time.sleep(1)
            time.sleep(3)
            print(".")
    print('network config:', wlan.ifconfig())
    return


TOPIC = b"topic_1"
MESSAGE = b"from_esp32"




def main(server="localhost"):

    do_connect()

    # c = MQTTClient("umqtt_client", server, ssl=True)
    c = MQTTClient("umqtt_client", server)
    c.connect()
    c.publish(TOPIC, MESSAGE)
    c.disconnect()

if __name__ == "__main__":
    main()
```