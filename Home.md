# 1. Overview
raspiEnergyLogger provides functionality to read electricity consumption using Efergy Home Energy System. Efergy Home Energy System consists of headunit and transmitter which reads electricity consumption and transmits data using 433MHz band. Headunit decodes data and shows electricity usage (Efergy Elite Classic):
![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyHW1.JPG)

Efergy Elite Classic transmitter:
![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyTransmitter.png)

# 2. efergyLogger
efergyLogger captures Efergy transmitter signal using USB DVB-T -receiver (RTL2838UHIDIR) and rtl_fm:
![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/raspiDAB_FM.png)
![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/raspiDAB_FM2.png)

Captured data is decoded using EfergyRPI_log and decoded values are stored into efergyParser/efergyLog.txt

1. Compile using: gcc -O3 -o EfergyRPI_log EfergyRPI_log.c  -lm 
1. Run using: ./runEfergy.sh  > efergyLog.txt

efergyLog.txt looks like this:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyLogTxt.PNG)

# 3. efergyParser
efergyParser parses electricity consumption from efergyParser/efergyLog.txt and publishes values using MQTT topic "home/technical/power". Home Assistant subscribes to this topic and shows electricity consumption.

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/Infrastructure.png)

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