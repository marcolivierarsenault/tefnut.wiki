# Physical connection

To control the Humidifier, we do need a physical device. 
[My Humidifier](http://www.thermolec.com/en/productview.aspx?type=product&id=68) (Like most) require a dry connection between the Ground and signal wire, when those 2 are connected the unit start, when they are disconnected the unit stop. 

As an example, this is my device. Connection can be achieved with a simple wire connector. 
![184F5014-4450-40C9-8F56-8539DE6B9618_1_105_c](https://user-images.githubusercontent.com/2634090/202077998-ab624f7f-5622-45e7-b0ba-e16a1b6288db.jpeg)

I will replace the Wire connector by a Raspberry pi + Relay hat that will manage the connection automatically. 
To do this I will use:
* Rapsberry pi 2B 
* [Relay Hat](https://www.pishop.ca/product/rpi-relay-board/)

Then I will connect the 2 wires (ground and signal) on one of the 3 Relay (I picked the 1st one) on the normally open circuit. _This imply, that when the pi is off, or that Tefnut is not running, the Relay will be open, in other words, the Humidifier will **NOT** work) 

This is what it will look like 

![image](https://user-images.githubusercontent.com/2634090/202078570-d3825b1a-34d1-4726-9a1f-0e59317fa2fe.png)
![image2](https://user-images.githubusercontent.com/2634090/202875708-b452aa25-4502-4cfa-96a4-0e192c40c3f0.jpeg)



# Software configuration

* Install Raspberry pi OS
* Install required software
```bash
# update pi
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install pip3 git python3 

# Install poetry
curl -sSL https://install.python-poetry.org | python3 -

# get the code
git clone git@github.com:marcolivierarsenault/tefnut.git

cd tefnut

# install dependencies
poetry install

# copy configs 
cp _template.settings.toml settings.toml
```
Configure config file [Configuration](https://github.com/marcolivierarsenault/tefnut/wiki/Installation#config-file)

```bash
# run program 
poetry run gunicorn --threads=2  -b 0.0.0.0:5000 main:app

# run the script even if logout of ssh
nohup poetry run gunicorn --threads=2  -b 0.0.0.0:5000 main:app &
```

## Run as a Service

Optionally you can turn the python script in a Linux service. 
To do this: 
1. Create service file `sudo vi /lib/systemd/system/tefnut.service`
```
[Unit]
Description=Tefnut
After=multi-user.target

[Service]
WorkingDirectory=/home/marco/tefnut
ExecStart=/home/marco/.local/bin/poetry run gunicorn --threads=2  -b 0.0.0.0:5000 main:app
User=marco
KillSignal=SIGINT


Restart=always
RestartSec=300

[Install]
WantedBy=multi-user.target
```
2. Configure the service
```bash
sudo systemctl daemon-reload
sudo systemctl enable tefnut.service
sudo init 6  # Reboot
```

3. After reboot, verify it is working: 

```bash
journalctl -u tefnut.service
sudo systemctl status tefnut.service
```

### Use on port 80
Port 80 is blocked by the os, and tefnut uses port 5000. If you want to forward the traffic from port 80 you can set an internal rule in the pi:
```bash
sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 5000
```