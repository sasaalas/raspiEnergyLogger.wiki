# 1. Overview 
Todo: description here

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/efergyHW1.JPG)

# 2. efergyLogger
1. Compile using: gcc -O3 -o EfergyRPI_log EfergyRPI_log.c  -lm 
1. Run using: ./runEfergy.sh  > efergyLog.txt

# 3. efergyParser
1. Install dependencies: pip3 install paho-mqtt
1. Modify runEfergyParser.sh to contain correct absolute paths to efergyParser and efergyLogger
1. Test that parser runs correctly using: ./runEfergyParser.sh
1. Add to crontab for example using: * * * * *  /your/path/to/raspiEnergyLogger/efergyparser/runEfergyParser.sh

# 4. Home Assistant
Add following configuration Home Assistant sensors.yaml:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistantConfiguration.PNG)

Home Assistant history looks something like this:

![](https://github.com/sasaalas/raspiEnergyLogger/blob/master/design/homeAssistanElectricityUsage.PNG)