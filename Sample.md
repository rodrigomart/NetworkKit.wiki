# Examples
_Example of client-server implementation_
 
 
## Client
_Simple client implementation_
```csharp
// Settings
var settings = new Networking.Settings();

// Network
var network = new Networking.Network(settings);

network.Start();
network.Linking("127.0.0.1:5100"); // Use IPv4 address or DNS name

while(true){
    Networking.Package package;
    if(network.Payload(out package)){
        // You code
    }
    Networking.Package.Recycle(package);
}
```


## Server
_Simple server implementation_
```csharp
// Settings
var settings = new Networking.Settings();

// Network
var network = new Networking.Network(settings);
network.Start(5100);

while(true){
    Networking.Package package;
    if(network.Payload(out package)){
        // You code
    }
    Networking.Package.Recycle(package);
}
```

## Example delivery
```csharp
// RELIABLE package
var package = Networking.Package.New();
package.Protocol = Networking.Protocol.Reliable;
package.Write("You text");
package.Write(1568.05f);

package.Send(package); // Send to all links
package.Send(package, link); // Send to a specific link

Networking.Package.Recycle(package);
```