# How to Setup your Update Server

!!!EXAMPLE STRUCTURE WITH ALL NEEDED FILES DOWNLOADABLE FROM THIS GITHUB! https://github.com/timfischbach/R-Lib8266/tree/main/UpdateServer !!!

First of all you need to create your folder on your http server. It needs to be public. All files needed for the update will be stored there.

Enter that folder and create a new file called "init" with no ending. Fill it like this:![](https://i.imgur.com/aRjr71m.png)

Save it and close it. Now upload the datareceive.php file from this repository to your folder: https://github.com/timfischbach/R-Lib8266/blob/main/UpdateServer/datareceive.php

Now create a empty file called "datalog.txt". Later, there will be all the data sent by dataTransmission() function. It'll look like this (MAC censored on this screenshot for data safety):![](https://i.imgur.com/UNIFJxG.png)

Last step is to add your compiled binary from your program and upload it to the folder. Name it like you declared in the init file and don't forget to add the version to the file name.

If you did everything right, your filestructure should now look something like this (IGNORE THE BETA FOLDER FOR NOW!):![](https://i.imgur.com/9QOwniu.png)

