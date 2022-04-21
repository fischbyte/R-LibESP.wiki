# How to Setup your Update Server

!!!EXAMPLE STRUCTURE WITH ALL NEEDED FILES DOWNLOADABLE FROM THIS GITHUB! https://github.com/timfischbach/R-Lib8266/tree/main/UpdateServer !!!

First of all you need to create your folder on your http server. It needs to be public. All files needed for the update will be stored there.

Enter that folder and create a new file called "init" with no ending. Fill it like this:![](https://i.imgur.com/aRjr71m.png)
Save it and close it. Now upload the datareceive.php file from this repository: https://github.com/timfischbach/R-Lib8266/blob/main/UpdateServer/datareceive.php