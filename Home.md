Welcome to the BowWow wiki!

Useful resources:

[[SO:How to interract android applications with a raspberry PI …?|https://stackoverflow.com/questions/15069857/how-to-interract-android-applications-with-a-raspberry-pi]]

[[Raspberry Pi Android App Communication|http://www.instructables.com/id/Raspberry-Pi-Android-App-communication/]]

[[Python Raspberry Pi REST API|https://www.jeremymorgan.com/tutorials/python-tutorials/how-to-rest-api-python/]]

Potential  client-server framework that could be used [[Retrofit|http://square.github.io/retrofit/]]

## Actual Links Used for Server Setup

[[Server Version Apache|https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md]]

[[Server Setup|http://my-music.mine.nu/images/rpi_raspianwheezy_setup.pdf]]

Process for getting the android app connecting with the Pi:

1) Install php on rapbian with the following command: sudo apt-get install php php-mysql
2) Restart the apache2 server: sudo service apache2 restart  
3) Verify that the apache2 server is running and can be accessed remotely. 
  a) Open http://localhost in any web browser and it should display the apache index page. 
  b) Type ifconfig in the linux terminal to get ip address for your machine
  b) Go to http://xxx.xxx.x.xxx (the ip address) in the web browser of a different machine on the same network and verify 
     that the index page is opened.
4) Make your apache2 root folder accessible by all (poses a potential security risk, need to investigate this); following commands can be used for that: 
  a) sudo chown pi /var/www/html (makes the linux user, owner of the folder... possible not needed)
  b) sudo chmod u+x /var/www/html (makes it accessible linux user with execute permission... possibly not needed)
  c) sudo chmod 777 -R /var/www/html (gives read/write/execute permission for the folder to all users)
5) In this folder create the php file from git code. This is what will process the input received from the POST android request.
6) Create android app with the git code.
7) For various requests enter the following urls:
  a) GET:  http://xxx.xxx.x.xxx/<text_file_name>.txt OR http://xxx.xxx.x.xxx/<json_file_name>.json
  b) POST: http://xxx.xxx.x.xxx/<php_file_name>.php