
## Home Assistant Integration

To make your Robot talking to your MQTT broker (like Home Assistant), please adapt the config.json file on the robot to your needs (MQTT broker address, username and password of the broker).

```
nano /mnt/data/valetudo/config.json
```

Then and simply add 
``` 
vacuum:
  - platform: mqtt
 ``` 

to your Home Assistant configuration.yaml file and you are done! More information to find [here](https://www.home-assistant.io/components/vacuum.mqtt/).