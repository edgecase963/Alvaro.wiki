# Alvaro server usage

```
# Minimal server
import alvaro, asyncio

server = Alvaro.Host("localhost", 8888)
asyncio.run( server.start() )
```


### Built in functions
Alvaro is also capable of executing blocks of code that you assign after certain events (such as data being received from a client)

```
import alvaro, asyncio


def gotMessage(client, data, metaData):
    print( "Message: {}".format(data) )

def newClient(client):
    print( "New connection from {}".format(client.addr) )
    client.sendData("Hello, World!")


server = alvaro.Host("localhost", 8888)

server.newClient = newClient
server.gotData = gotMessage

asyncio.run( server.start() )
```


### Using SSL
Alvaro is capable of using SSL for added security.

```
import alvaro, asyncio


server = alvaro.Host("hostname.com", 8888)

asyncio.run( server.start(useSSL=True, sslCert="path/to/cert.crt", sslKey="path/to/key.key") )
```
