# SMARTBENCH
This is wiki of the SmartBench project. There is explained everything you need to know.

<p align="center">
  <img src="https://github.com/user-attachments/assets/78250eb4-df56-4bea-be33-284456dd7332" width="544" />
</p>

## 1. Project Overview
Smartbench is the final project for our IoT subject for this course, for which we have created an intelligent bench with an integrated **RaspberryPi** to encourage social cohesion around university campuses and social areas using the latest 4.0 technology. Having a futuristic and appealing design, our bench will be reactive  to human interaction through tools such as databases in the cloud, API interactions, and many more sensors and actuators.

## 2. Repository Structure (Final)
xxx
xxx
xxx
xxx
xxx
xxx

## 3. Core Python Files

### 3.1 buttonThingSpeak.py
Role:
- Detects button presses
- Sends interaction events to ThingSpeak

Responsibilities:
- Read GPIO button state
- Upload data using HTTP GET requests
This file is central for usage metrics such as button presses per day.

### 3.2
### 3.3
### 3.4
### 3.5
### 3.6
### 3.7

## 4. Audio Integration

## 5. System Automation & OS Management

## 6. Data Storage & Visualisation

## 7. Deployment Workflow

## 8. Replication Guide (Summary)











## 1. Prerequisites
In order to successfully setup and run the automatized bench, there are severall prerequisites we must ensure we fullfill. Which would be the following:

- The bench device must be connected at all times to energy supply.
- Each sensor connected to the **RaspberryPi** must be connected to the corresponding port to ensure a successfull functionality. Being the button sensor connnected to port **D5** in the **Grove hat**, and the LED light bar plugged in port **D18**. All the other sensors which require a wired connection must be connected through the correct port.
- As we are going to execute the automatization process from another device which is not the **RaspberryPi** itself, we highly suggest connecting the latter via a **LAN** wire.
- Using the **SSH (Secure Shell)** protocol will be possible as long as both devices are connected to the same network, so the device to execute the automatization process from should also be connected via a **LAN** wire to the same network.
- Tools such as **Python** and **Git** already come pre-installed in the device's SD memory card.
- Have the **SSH** protocol enabled from the raspi.
  
The devide should look like the following image in order to proceed with the execution (the image shows the internal structure of the device, without its design shell):

<p align="center">
  <img src="https://github.com/user-attachments/assets/7a2c7016-7834-4eee-a5d6-742583bdc164" />
</p>

## 2. SSH Connection
To establish the connection between the **RaspberryPi** and our device, we will first have to get the former's **Ip Address**, with the following command executed in the raspi's terminal:
```bash
hostname -I
```
Now from the device we plan to execute everything from, we will need to execute the following order to successfully connect to the device via the **SSH** protocol from our device's terminal:
```bash
ssh admin@<the IP address obtained in the last command>
```
We might also be asked to accept the protocol establishment and introduce the raspi's password to connect. Which the password is just *admin*. After that, we should see that we are now inside the raspi and be able to access all of its containing files.

## 3. Start/Stop the Execution
To start and stop the automatization process, we have created a respective **bash** file for each task. We will first have to move to the directory where these files are. 

```bash
cd ~/SmartBench---Group-7/
```
(This step is not necessary if you directly clone the repository, as you will be directly sent to this working directory)

In this directory, we will have all the files that have been created in order to make the bench project functional, we have decided to keep all the files created throughout the whole project even though they are not strictly essential. The corresponding **bash** files to start and stop the process are these:
- **start_cli.sh** (For starting the process)
- **stop_smartbench.sh** (File to stop the automatizion process)
These two files contain all the necessary instructions and files needed to carry out the process, and the final scripts used to create the process are stored in the **/final** directory. Which has the following structure:

```bash
final/
├── button_control.py
├── influxdata-archive_compat.key
├── led_weather.py
├── notif_flash.py
└── weather_influx.py
```

Finally, to start and stop the process these are the required commands to run in a terminal:
To start the process:
```bash
./start_cli.sh
```
And to finish it:
```bash
./stop_smartbench.sh
```
