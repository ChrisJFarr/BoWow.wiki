# Raspberry Pi Setup

## Installing Raspbian and initial set up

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


## Raspberry Pi (Backup) Image Storing
## Restore Raspberry Pi from Image
### todo Document steps for image storing process using link below
[[Backup Pi Image|https://lifehacker.com/how-to-clone-your-raspberry-pi-sd-card-for-super-easy-r-1261113524]]

### Alternate Raspberry Pi Documentation
[[Build REST API|http://www.robert-drummond.com/2013/05/08/how-to-build-a-restful-web-api-on-a-raspberry-pi-in-javascript-2/]]

## Raspberry Pi Server Misc
[[Setup Raspberry Pi Web Server On Internet|http://raspberrywebserver.com/serveradmin/get-your-raspberry-pi-web-site-on-line.html]]