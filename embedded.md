Embedded development stuff, ooh!

# arduino
## install cli
* download the cli: https://github.com/arduino/arduino-cli

```bash
# config
arduino-cli config init

# get board index
arduino-cli core update-index

# find board
arduino-cli board list

# install board core
arduino-cli core install arduino:avr
arduino-cli core list
```

## arduino
* download the ide: https://www.arduino.cc/en/main/software
* untar file
* navigate to directory
* install ```./install.sh```

## environment
```bash
# serial port
sudo chmod a+rw /dev/ttyACM0
```

## sketches
```bash
# new sketch
arduino-cli sketch new MyFirstSketch

# compile
arduino-cli compile --fqbn arduino:avr:uno MyFirstSketch

#upload
arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:uno MyFirstSketch
```

# sigrok
* plug in analyzer
## install sigrok
```bash
sudo apt-get update -y
sudo apt-get install -y sigrok
```

# pulseview
* start pulseview: ```sudo pulseview```