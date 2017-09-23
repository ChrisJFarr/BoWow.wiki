# Welcome to the BowWow wiki!

## Installing raspbian and setting up

* Put the SD card in your windows machine (Well if you are using the windows OS)
* Get the latest raspbian image from this page [[Download Rapbian|https://www.raspberrypi.org/downloads/]]
* Install win32DiskImager from this page on your windows machine... If that is the OS you are using to flash the image 
  [[Download Win32 Disk Imager|https://sourceforge.net/projects/win32diskimager/]]
* Run the application with the selected SD card and the image just downloaded. First Write and then Verify
* YAY! Its flashed..
* Now turn it on in the PI
* Connect to the internet before trying to install or update anything
* Open the terminal and run the following command "sudo raspi-config", this will be to setup the keyboard and the timezone
* Run the following command to update all the programs or whatevs "sudo apt-get update && sudo apt-get upgrade"

## Actual Links Used for Server Setup

[[Server Version Apache|https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md]]

[[Server Setup|http://my-music.mine.nu/images/rpi_raspianwheezy_setup.pdf]]

## Process for getting the android app connecting with the Pi:

* Install php on rapbian with the following command: `sudo apt-get install php php-mysql`
* Restart the apache2 server: `sudo service apache2 restart`  
* Verify that the apache2 server is running and can be accessed remotely. 
  - Open `http://localhost` in any web browser and it should display the apache index page. 
  - Type ifconfig in the linux terminal to get ip address for your machine
  - Go to `http://xxx.xxx.x.xxx` (the ip address) in the web browser of a different machine on the same network and verify 
    that the index page is opened.
* Make a different folder as your apache2 root foler
  - To change root folder from /var/www/html/ to the current folder. Use this command to navigate to where the 
    configuration file is located "cd /etc/apache2/sites-enabled/"
    -- Edit the file to change to the different folder "sudo nano 000-default.conf" and change /var/www/html to your 
       folder
  - To allow apache2 access to the server files navigate to the current folder "cd /etc/apache2/"
    -- Edit the file and in the <directory> tag locate "var/www" and use this command to edit that line "sudo nano 000-
       default.conf" to your new folder
* Make your apache2 root folder accessible by all (poses a potential security risk, need to investigate this); following 
  commands can be used for that: 
  - `sudo chown pi /var/www/html` (makes the linux user, owner of the folder... possible not needed)
  - `sudo chmod u+x /var/www/html` (makes it accessible linux user with execute permission... possibly not needed)
  - `sudo chmod 777 -R /var/www/html` (gives read/write/execute permission for the folder to all users)
* In this folder create the php file from git code. This is what will process the input received from the POST android 
  request.
* Create android app with the git code.
* For various requests enter the following urls:
  - GET:  `http://xxx.xxx.x.xxx/<text_file_name>.txt` OR `http://xxx.xxx.x.xxx/<json_file_name>.json`
  - POST: `http://xxx.xxx.x.xxx/<php_file_name>.php`

## Prototype screens
Go to this link to view proposed ui: [[Request-Response UI Mock|https://pr.to/B478GA/]]

### Other Useful resources:

[[SO:How to interract android applications with a raspberry PI …?|https://stackoverflow.com/questions/15069857/how-to-interract-android-applications-with-a-raspberry-pi]]

[[Raspberry Pi Android App Communication|http://www.instructables.com/id/Raspberry-Pi-Android-App-communication/]]

[[Python Raspberry Pi REST API|https://www.jeremymorgan.com/tutorials/python-tutorials/how-to-rest-api-python/]]

Potential  client-server framework that could be used [[Retrofit|http://square.github.io/retrofit/]]

### Raspberry Pi Video/picamera Python

[[Raspberry Pi picamera module|https://www.raspberrypi.org/documentation/usage/camera/python/README.md]]

[[Video format conversions|http://raspi.tv/2013/another-way-to-convert-raspberry-pi-camera-h264-output-to-mp4]]

[[Running conversion from python syntax|https://raspberrypi.stackexchange.com/questions/17017/how-insert-a-command-line-command-in-python-script/17029]]

[[Streaming video over Pi|http://www.instructables.com/id/How-to-Make-Raspberry-Pi-Webcam-Server-and-Stream-/]]

[[Playing video on Raspberry Pi||https://www.raspberrypi.org/documentation/usage/video/]]


### Feeding camera stream into python app

[[open cv and picamera|http://picamera.readthedocs.io/en/release-1.10/recipes1.html]]

### Arduino Uno
[[connecting dc motor to Arduino|https://www.allaboutcircuits.com/projects/control-a-motor-with-an-arduino/]]

[[connecting Arduino Uno to Raspberry Pi|https://conoroneill.net/connecting-an-arduino-to-raspberry-pi-for-the-best-of-both-worlds/]]

[[Python talking to Arduino Uno|http://www.silvinopresa.com/how-to/python/control-a-servo-with-arduino-and-python-vpython/]]

[[Arduino Uno talking to iPhone with Python|https://github.com/antibody-br/ServoControl]]

### Raspberry Pi
[[Raspberry Pi and Arduino Robot Platform|http://www.instructables.com/id/How-to-Make-a-ArduinoRaspberry-Pi-Robot-Platform/]]

### Uno/Pi/Python
[[Control your Arduino via Python with your Raspberry Pi|http://www.akeric.com/blog/?p=2420]]

### Object Tracking
[[Object Tracking using OpenCV|https://www.learnopencv.com/object-tracking-using-opencv-cpp-python/]]

[[Object Tracking using OpenCV tutorial|http://www.pyimagesearch.com/2015/09/21/opencv-track-object-movement/]]