
## Cesium for Liquid Galaxy Wiki

### Running the Application:

* Clone or download this repository
* cd into the directory of this repository
* `npm install`
* `node server.js` or `node server.js --port XXXX` to deploy on port number XXXX. The default port number is 8081
* Cesium can now be accessed at http://localhost:8081. Open http://localhost:8081 on your web browser.
* Try out the HelloWorld Example to test Cesium
* Lets open the file to be used for Master display: http://localhost:8081/Apps/Master-Client.html
* Now open the file to be used for Slave display: http://localhost:8081/Apps/Slave-Clone.html
* Move the camera using the mouse on the Master display and the Slave will follow suit.

###Note

* As of now, there are separate files for Master and Slaves; but as this project progresses, a single file would serve for both Master and Slave displays with different URL parameters.