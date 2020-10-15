![Logger V2](https://static.wixstatic.com/media/8aa5ba_eabf6e721e0942da8af909aaad158b0e~mv2.png/v1/fill/w_850,h_396,al_c,q_85,usm_0.66_1.00_0.01/Artboard%201%20copy%206-16.webp)

**_Some of the tabs are available with advanced [Roles](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Roles)_**

# Actual Values



# Config


# Network


# LOG


# Production 

To be able to access this tab you have to have a [production access role ](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Roles#loggerv1_leve19production-logger)

# Interfaces

## Ethernet local / WiFi Ap

Typically supported Physical devices with Ethernet communication
* Sunny Island 6h/8h
* SMA Energy Meter
* SunSpec inverters such as ABB (Fimer)

## CANBUS 1
* Preconfigured for Solar MD Batteries with PL/EM/EX BMS.

Correctly installed batteries will be automatically displayed under the [My Devices](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/My-Devices) section.

## CANBUS 2 
* Can be configured for active communication with Inverters with Digital communication - full manuals [here](http://www.solarmd.com/inverter-compatibility-solar-md) 

The selected CAN-BUS bridge displayed as a [Virtual Device](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Virtual-Devices) under the [My Devices](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/My-Devices) section.

Both CANBUS1 and CANBUS 2 can be changed to serve the opposite purpose

## RS232-1(Serial port)

Serial ports support RS232-1 communication with devices at an Interface speed of 2400 b/s

This is mainly used for [Axpert MKS/KING](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Axpert-MKS-KING) inverters communication for physical devices or combination into a virtual Device [Axpert Ai](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Axpert-Ai)

## RS485-1

This interface is used to communicate with some RS485 devices such as [Carlo Gavazzi meter](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Carlo-Gavazzi-meter) and [Sungrow String](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Sungrow-String) inverters

The user needs to add the installed device and set the interface Baudrate, after this _**Scan for Device**_

# SSH console

Find the most useful Linux commands for quick access _**[HERE](https://www.raspberrypi.org/documentation/linux/usage/commands.md)**_

You need to have [SSH console access role](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Roles#loggerv1_llevel3ssh-console-access) to be able to see this field.


# Installed Devices

Once the [Interfaces](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Logger-myPower#interfaces) are enabled for the devices and the physical installation is completed, the installed devices appear in this tab, indicating the status of the device, firmware, and software version. You need to have [Subdevice edit role](https://github.com/solarmd-pty-ltd/myPower24-WEB/wiki/Roles#loggerv1_level1subdevice-list-edit) to be able to see this tab

# System Settings

This tab allows software reboot of the logger (restarts mypower24 software) or System Reboot (reboots Linux)