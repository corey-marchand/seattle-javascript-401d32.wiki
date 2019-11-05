## TCP (Transmission Control Protocol)
   * defines how to establish and maintain a network conversation via which application programs can exchange 
     data. TCP works with the Internet Protocol (IP), which defines how computers send packets of data to each 
     other. Together, TCP and IP are the basic rules defining the Internet. TCP is defined by the Internet 
     Engineering Task Force (IETF) in the Request for Comment (RFC) standards document number 793.
   * Ex: 
      * a Web server sends an HTML file to a client, it uses the HTTP protocol to do so. The HTTP program layer 
        asks the TCP layer to set up the connection and send the file.  The TCP stack divides the file into 
        packets, numbers them and then forwards them individually to the IP layer for delivery. Although each 
        packet in the transmission will have the same source and destination IP addresses, packets may be sent 
        along multiple routes. The TCP program layer in the client computer waits until all of the packets have 
        arrived, then acknowledges those it receives and asks for the retransmission on any it does not (based on 
        missing packet numbers), then assembles them into a file and delivers the file to the receiving 
        application. 

## TCP Server Example:
```
var net = require('net');
 
// Configuration parameters
var HOST = 'localhost';
var PORT = 1234;
 
// Create Server instance 
var server = net.createServer(onClientConnected);  
 
server.listen(PORT, HOST, function() {  
  console.log('server listening on %j', server.address());
});
function onClientConnected(sock) {  
  var remoteAddress = sock.remoteAddress + ':' + sock.remotePort;
  console.log('new client connected: %s', remoteAddress);
 
  sock.on('data', function(data) {
    console.log('%s Says: %s', remoteAddress, data);
    sock.write(data);
    sock.write(' exit');
  });
  sock.on('close',  function () {
    console.log('connection from %s closed', remoteAddress);
  });
  sock.on('error', function (err) {
    console.log('Connection %s error: %s', remoteAddress, err.message);
  });
};
```