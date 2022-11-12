# Installation

Download, install and run tefnut
```bash
git clone git@github.com:marcolivierarsenault/tefnut.git

cd tefnut

# install dependencies
pip3 install -r requirements.txt
```

Configure config file [Configuration](#Configuration)

```bash
# run program 
python3 tefnut.py

# run the script even if logout of ssh
nohup python tefnut.py &
```

# Configuration 

For Tefnut to work there are essential 3 main component required
1. RaspberryPi or other physical way to control your humidifier 
1. Access to outdoor temperature 
1. Access to indoor humidity

## RaspberryPi configuration 

Information for RaspberryPi can be found HERE, 

  
## Weather API
  
<img src='https://openweathermap.org/themes/openweathermap/assets/img/logo_white_cropped.png' width='200'>

In order to do proper Humidity calculation, we need to know the outside temperature. To do so we use [OpenWeather API](https://openweathermap.org/api). Simply [register](https://home.openweathermap.org/users/sign_up) for the **FREE** access to weather data. You will need to add your API key in the configuration file. You also need to get your latitude and longitude value to get the appropriate weather information.

```toml
[WEATHER]
api_key = "123123123123123123123123123" # API Key 
lat = "45.50" # Montreal Latitude
lon = "-73.56" # Montreal Longitude
```

## Ecobee
![image](https://user-images.githubusercontent.com/2634090/201447688-8814a33e-4026-4df6-a0fb-dca7b9cf50f1.png)


# Optional Configurations

## Remote Logging 

Tefnut is configure to be able to work with a remote logging server (given that this is running on a Raspberry pi behind my furnace and I do not enjoy going there physically.) 

![Loki](https://grafana.com/static/img/logos/logo-loki.svg)

I you want remote logging, you need a [Loki server](https://grafana.com/oss/loki/). 

You can then add it to your configuration: 

```toml
[LOKI]
enable = true
name = "tefnut-dev"
url = "http://127.0.0.1:3100/loki/api/v1/push"
```

if you do not want any, you can delete all of this section or set it to false

```toml
[LOKI]
enable = false
```

## Influx DB

# Config File

