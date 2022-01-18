# Introduction
Unlike the DM view, which is a static website, the player view dynamically filters out any content unknown to the player. Because of that, it needs an additional layer of complexity to filters those data out. A web server takes care of that.

The entire app is written in Javascript, this includes the server for the player view. In order to be able to run it you'll first need to install Node.js on your computer.

# Installing
1. Download the latest [release](https://github.com/ornato-t/DiA-dynMap/releases) from this repository (be sure to download the player view, not the DM view).
2. Unzip the `playerView.zip` somewhere. This will be the server's location on your PC.
3. Install [Node.js](https://nodejs.org/en/download/) from its website.
4. Open a terminal window (command prompt or powershell on Windows) and navigate to the `player` folder.
5. Inside the folder, type the following command `npm install`. This will install the necessary package to run the app.
6. Once the installation is complete, run `npm start`.
7. If everything has worked correctly you'll receive an output saying something similar to:

>Listeing on http://192.168.1.XX:80

8. XX will be two integers, depending on your local IP address. That's where you'll find the app on your browser. Browse to that location and enjoy the app. Anyone connected to the same network will be able to open the player view in their browser.
9. Enjoy!
   
_Note: you may receive a different output, such as two addresses instead of one. In this case one will probably be `127.0.0.1:80`. Do note that such address cannot be opened by anyone but your computer, so it won't work on other devices. On the other hand `192.168.1.XX:80` will work anywhere on the network._

# Additional notes
You'll have to manually edit the JSON file `/data/data.js` to keep the player view up to date. At the time of writing there are no ways to automate the process nor any plans to add such a feature. You'll find a the schema used by `data.js` in the [`README.md`](https://github.com/ornato-t/DiA-dynMap#data-structure) file. If you are not familiar with JSON check out this [guide](https://docs.fileformat.com/web/json/). 

If you make any edit to `data.js` while the app is running you'll have to restart it in order for the changes to take effect. Head over to the terminal windows running the server and hit `CTRL + C` answer Y to the prompt and you'll have closed the app. Then run once again `npm start`.