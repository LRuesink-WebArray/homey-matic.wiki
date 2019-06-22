# Install RedMatic addon

Download the latest RedMatic stable release from [here](https://github.com/rdmtc/RedMatic/releases).

# Install Mosquitto addon

Download the latest stable release from [here](https://github.com/hobbyquaker/ccu-addon-mosquitto/releases)

You can also use any existing mqtt broker installation, but the Homey app currently does not support authentication or TLS.

# Import flow

Open Node Red: `http://<ccu ip>/addons/red`

Import the required flow for Homey as a new flow by copying the json file from [here](https://gist.github.com/twendt/95fd01690aa5e84819f5ecf306aeb6ac).
