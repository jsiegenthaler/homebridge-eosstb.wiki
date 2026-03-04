A collection of scripts to control your TV Volume and Mute functions, using the Apple TV Remote capability of your iDevice.
Replace the IP address shown in the examples below with the IP address of your TV.

If you have any examples you would like to share, please [create a feature request](https://github.com/jsiegenthaler/homebridge-eosstb/issues/new?assignees=&labels=enhancement&template=feature-request.md&title=).

## Control Samsung TVs using samsungctl
Uses samsungctl,  a library and a command line tool for remote controlling Samsung televisions via a TCP/IP connection. It currently supports both pre-2016 TVs as well most of the modern Tizen-OS TVs with Ethernet or Wi-Fi connectivity. 

samsungctl is available from various sources:
* [samsungctl from Ape](https://github.com/Ape/samsungctl). Original author. No longer being developed, archived July 2024
* [samsungctl from kdschlosser](https://github.com/kdschlosser/samsungctl). A fork of Ape's code with extra capabilities. No longer being maintained as of November 2025

### Installing samsungctl on a Raspberry Pi
Since this program is not on PyPI, you need to ensure you have python3 and pip3 installed, then clone the repository and install it manually. The samsungctl from Ape works well with the Samsung UE40D5000 TV and HT-D5500 Home Theater.

```
git clone https://github.com/Ape/samsungctl.git
cd samsungctl
pip3 install . --break-system-packages
```
Alternatively, if you just want to run it without installing:
```
python3 -m samsungctl
```



### Key Codes
See the [Key Codes wiki page](https://github.com/jsiegenthaler/homebridge-samsungtvht/wiki/Key-Codes) for a list of common key codes for Samsung TVs.

### Volume and Mute control

#### Volume Up
`samsungctl --host 192.168.0.151 --name HomeKit --timeout 0.2 KEY_VOLUP`

#### Volume Down
`samsungctl --host 192.168.0.151 --name HomeKit --timeout 0.2 KEY_VOLDOWN`

#### Mute
`samsungctl --host 192.168.0.151 --name HomeKit --timeout 0.2 KEY_MUTE`