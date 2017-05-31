### For Python/Raspberry Pi
- You will also need [Python 3.x.x](https://www.python.org/downloads/) for the Raspberry Pi in order to get the temperature-monitoring and camera stream going.
- The thermometer script is dependent on a package called _pymongo_
- You'll also need a [DS18B20 Waterproof Digital Temperature Sensor](https://www.adafruit.com/product/381) to read temperatures
- After you've cloned the repository:

- Open a terminal, navigate to your local clone (folder), and type:
```sh
sudo apt-get install python-pip
pip install pymongo
```

- You'll need to create an account, a brewery, and finally a batch which the temperatures belong to
- Copy the ID of the batch you want to monitor, and paste it in the "batchID" variable on line #18 in the _thermometer.py_ script
- Enter the values for _host_, _port_, _user_, _password_, _database_, and _authSrc_ on lines #10-15 in the script.

- Finally, navigate to the folder _temperature_. Type:
```sh
sudo python thermometer.py
```

#### Autorun on reboot

**The launcher.sh script is used to run the python script on reboot**

_In order to get this working, you'll need to do the following:_

```sh
sudo crontab -e

@reboot sh /home/pi/brewpi/launcher.sh >/home/pi/logs/cronlog 2>&1
```