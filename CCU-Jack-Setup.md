# Introduction

[CCU Jack](https://github.com/mdzio/ccu-jack) is a great AddOn written in Go that can be installed on the CCU. It connects locally to the CCU XMLRPC API and provides the data via Rest and MQTT. The MQTT server is already integrated into the process itself. This replaces the Mosquitto AddOn and also the need to install Node Red for the connection from the Homey App.

The CCU Jack currently does not have support for CUxD, but a Pull Request already exists and is being worked on. It will however take some time until it will be available.

The CCU Jack is also the only way to use authentication for accessing the CCU from the Homey Homematic App.

# Setup

If you already have the Mosquitto AddOn or any other MQTT AddOn installed then you either have to uninstall that or change the MQTT Port and PortTLS of CCU Jack in `/usr/local/addons/ccu-jack/ccu-jack.cfg`. Otherwise CCU Jack will not start as the ports are already allocated by Mosquitto. Then you also have to set the MQTT port in the settings of the Homey Homematic App. 

The installation process of CCU Jack on the CCU is described [here](https://github.com/mdzio/ccu-jack).

