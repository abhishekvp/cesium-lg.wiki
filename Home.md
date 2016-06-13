
## Cesium for Liquid Galaxy Wiki

### Deploy the Application:

* Clone or download this repository
* cd into the directory of this repository
* `npm install`
* `node server.js` or `node server.js --port XXXX` to deploy on port number XXXX. The default port number is 8081
* Cesium can now be accessed at http://localhost:8081. Open http://localhost:8081 on your web browser.
* Try out the Hello World Example to test Cesium.
* You may now terminate/kill the server.
* Get the IP of the system that will have the server running.
* Change 'localhost' to the IP in these files: [server.js](https://github.com/abhishekvp/cesium-lg/blob/master/server.js#L131),
[Master-Client.html](https://github.com/abhishekvp/cesium-lg/blob/master/Apps/Master-Client.html#L23) and [Slave-Clone.html](https://github.com/abhishekvp/cesium-lg/blob/master/Apps/Slave-Clone.html#L25).
* Run the server: `node server.js` or `node server.js --port XXXX`
* On the Master system, open http://SERVER-IP:8081/Apps/Master-Client.html
* On the Slave system, open http://SERVER-IP:8081/Apps/Slave-Client1.html?yaw=45
* Move the camera using the mouse on the Master display and the Slave will follow suit.

###Note

* As of now, there are separate files for Master and Slaves; but as this project progresses, a single file would serve for both Master and Slave displays with different URL parameters.