# Alvaro Server Usage

```python
# Minimal server
import alvaro, asyncio

server = Alvaro.Host("localhost", 8888)
asyncio.run( server.start() )
```
Check out how to connect to your servers from another location via a client node [here.](https://github.com/edgecase963/Alvaro/wiki/Clients)


## Built in functions
Alvaro is also capable of executing blocks of code that you assign after certain events (such as data being received from a client)

```python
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

Interchangeable functions for a server:
```python
server.lostClient(client)   # Used when a connection is lost

server.newClient(client)   # Used when a new connection is made

server.gotData(client, data, metaData)   # Used when the server receives a message

server.loggedIn(client, user)   # Used when a client logs into an account

server.downloadStarted(client)   # Used when a download is initiated

server.downloadStopped(client)   # Used when a download finishes

server.serverStarted(server)   # Used when the server first starts
```


## Using SSL
Alvaro is capable of using SSL for added security.

```python
import alvaro, asyncio


server = alvaro.Host("hostname.com", 8888)

asyncio.run(
            server.start(
                         useSSL=True,
                         sslCert="path/to/cert.crt",
                         sslKey="path/to/key.key"
                         )
            )
```
When a server is using SSL, all clients connecting must have the proper SSL certificate in order to connect. If they don't the connection will be refused.


## Meta-Data
Alvaro has the ability to transfer `metaData` across a network. This allows you to send extra chunks of information about data _with_ the data you are sending.

MetaData comes in the form of a dictionary variable and lets you describe what type of information you are sending and/or send extra bits of information alongside your data. This helps immensely with efficiency.

```python
meta = {"From Server?": True,
        "Is Alive?": True}

client.sendData("My data", metaData=meta)
```


## Adding users to your server
There is the option to add users to your server as well. This can make identifying and managing connections somewhat easier.
When creating a server, Alvaro will also allow you to make logging in a requirement in order to connect.

```python
server = alvaro.Host("localhost", 8888, loginRequired=True)

server.addUser("username", "password123")
```
When `loginRequired` is set to `True` each connecting client must also have the `loginRequired` variable set to `True` and a given login must also be provided.

You can change the `loginTimeout` variable if you don't want clients with no login to stay connected for long. The default is `12.`
```python
server.loginTimeout = 6
```


## Blacklisting
If too many login attempts are detected, Alvaro will automatically blacklist an IP address. You can change the parameters of this feature to better fit your needs.

The default login attempt limit is 6 attempts. After that, the address will be blacklisted.
> When an address is blacklisted, the server will immediately disconnect it and refuse future connections

```python
server.defaultBlacklistTime = 600   # in seconds

server.blacklistLimit = 6

server.blacklistThreshold = 1800
        # The server will only look at login attempts that happened within this time frame.
        # (within the past 1800 seconds is the default)
```

It is also possible to manually blacklist an address with the following line:

`server.blacklistIP("127.0.0.1", bTime=600)`

Or if you have a `Client` class:

`client.blacklist(bTime=600)`


## Download Monitoring
When a client sends a large amount of data it may take some time to fully download all of its contents. After the length of the client buffer exceeds `server.download_indication_size`, it will execute the `downloadStarted` function. From there, you can monitor the progress of the download as it moves along.

```python
def downloadStarted(client):
    print("Download started...\n")
    while client.downloading:
        dProg = client.getDownloadProgress()
        sys.stdout.write("\r{}%    ".format( dProg[0]/dProg[1] * 100. ))
        sys.stdout.flush()
```
The function `getDownloadProgress` for a client returns 2 variables: `( <current_buffer>, <target_buffer> )`. Basically, how much it's downloaded so far and the total amount it's trying to download.

You can modify the `download_indication_size` to execute `downloadStarted` after the buffer for any client reaches which ever amount you specify if the default amount `10240` doesn't feel right for your project.


## Saving Server Information
Alvaro also allows you to save important information that you may want to preserve (such as the blacklist or login attempts) and re-load them after the server starts back up again using the `save` and `load` functions.

Using these features:
```python
server.save("My_Server_Info", password="test321")

server.load("My_Server_Info", password="test321")
```

If, for whatever reason, you want the server to save other variables to that file, you can modify the `_save_vars` variable.

The `_save_vars` variable lies within the `Host` class and is a `list` type.
```python
# Default _save_vars value:
self._save_vars = ["blacklist", "loginAttempts"]
```

If you experiment around a bit with the `save` and `load` functions of an Alvaro server, you'll notice that they don't block and, instead, pass the function on to the running Asyncio loop to later load/save server information, while your code continues on. This can be an issue if you need to execute more code while also ensuring that the server is loaded/saved _first._

Because of this reason, the `save` and `load` functions now come with **optional blocking**

```python
server.save("My_Server_Info", password="test321", wait=True)
print("The server will have been saved for sure before this prints")

server.load("My_Server_Info", password="test321", wait=True)
print("All of the server information has been loaded")
```
**Note:** The `wait` variable is set to `False` by default to save time

Setting the `wait` variable to `True` makes the `load` and `save` functions _blocking_ functions. This is especially useful if you need to ensure that the server is saved or loaded before continuing on with your code.