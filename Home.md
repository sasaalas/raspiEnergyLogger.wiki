# 1. Overview and requirements
raspiEnergyLogger provides functionality to capture and decode electricity usage from Efergy home energy -system. Efergy -system consists of transmitter and display -unit and in this project we capture electricity usage using Efergy Elite classic. MQTT broker is required and in this example there is RabbitMQ running at 192.168.0.2:1883

Efergy display unit looks like this:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyHW1.JPG)

# 2. efergyLogger
efergyLogger captures and decodes electricity consumption from Efergy transmitter using rtl_fm and EfergyRPI_log. Decoded values are stored into efergyParser/efergyLog.txt

1. Compile using: gcc -O3 -o EfergyRPI_log EfergyRPI_log.c  -lm 
1. Run using: ./runEfergy.sh  > efergyLog.txt

# 3. efergyParser
efergyParser parses electricity consumption from efergyParser/efergyLog.txt and publishes values using MQTT topic "home/technical/power" 

1. Install dependencies: pip3 install paho-mqtt
1. Modify runEfergyParser.sh to contain correct absolute paths to efergyParser and efergyLogger
1. Test that parser runs correctly using: ./runEfergyParser.sh
1. Add to crontab for example using: * * * * *  /your/path/to/raspiEnergyLogger/efergyparser/runEfergyParser.sh

# 4. Home Assistant
Add following configuration Home Assistant sensors.yaml:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistantConfiguration.PNG)

Home Assistant history looks something like this:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistanElectricityUsage.PNG)