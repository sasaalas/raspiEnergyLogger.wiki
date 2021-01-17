# 1. Overview and requirements
raspiEnergyLogger provides functionality to read electricity consumption using Efergy Home Energy System. Efergy Home Energy System consists of headunit and transmitter which reads electricity consumption and transmits data using 433MHz band. Headunit decodes data and shows electricity usage (Efergy Elite Classic):

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyHW1.JPG)

# 2. efergyLogger
efergyLogger captures Efergy transmitter signal using rtl_fm and decodes captured data using EfergyRPI_log. Decoded values are stored into efergyParser/efergyLog.txt

1. Compile using: gcc -O3 -o EfergyRPI_log EfergyRPI_log.c  -lm 
1. Run using: ./runEfergy.sh  > efergyLog.txt

# 3. efergyParser
efergyParser parses electricity consumption from efergyParser/efergyLog.txt and publishes values using MQTT topic "home/technical/power". In this project we have RabbitMQ with MQTT -plugin running at 192.168.0.2:1883

1. Install dependencies: pip3 install paho-mqtt
1. Modify runEfergyParser.sh to contain correct absolute paths to efergyParser and efergyLogger
1. Test that parser runs correctly using: ./runEfergyParser.sh
1. Add to crontab for example using: * * * * *  /your/path/to/raspiEnergyLogger/efergyparser/runEfergyParser.sh

# 4. Home Assistant
Make sure that MQTT broker is configured correctly:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistantMQTT.PNG)

Add following configuration into sensors.yaml to read published data:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistantConfiguration.PNG)

When configuration is correct, Home Assistant history looks something like this:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistanElectricityUsage.PNG)