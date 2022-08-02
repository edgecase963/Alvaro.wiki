# Alvaro Server Usage

```python
# Minimal server
import alvaro, asyncio

server = alvaro.Host("localhost", 8888)
asyncio.run( server.start() )
```
Check out how to connect to your servers from another location via a client node [here.](https://github.com/edgecase963/Alvaro/wiki/Clients)

Default server variables:
```python
server = alvaro.Host(
    addr,
    port,
    verbose = False,
    logging = False,
    logFile = None,
    loginRequired = False,
    multithreading = True,  # Not recommended
    useTermColors=True
)
```


## Connection Class
When a server gets a new connection, a message is received or some other function is executed on the server side, the "client" object displayed in this wiki is actually a "Connection" class.

Here are some variables you may need to use with each new connection;

```python
# "client" = "class Connection()"

client.addr
# The IP address - string

client.port
# The port - integer

client.verifiedUser
# Whether or not this client has logged in - boolean

client.currentUser
# The user class if this client is logged in - otherwise it's equal to "None"

client.downloading
# Whether this client is currently sending/receiving a download - boolean

client.server
# The server (host) class

client._usr_enc
# Whether or not this client is currently encrypting traffic with the user's password - boolean
# You likely won't need this variable
```


## Built in functions
Alvaro is also capable of executing blocks of code that you assign after certain events (such as data being received from a client)

As of version 1.2.0 every interchangeable function should be asynchronous. This helps improve efficiency

```python
import alvaro, asyncio


async def gotMessage(client, data, metaData):
    print( "Message: {}".format(data) )

async def newClient(client):
    print( "New connection!" )
    print( "IP Address: {}".format(client.addr) )
    print( "Port:       {}".format(client.port) )

    client.sendData("Thank you for connecting!")


server = alvaro.Host("localhost", 8888)

server.newClient = newClient
server.gotData = gotMessage

asyncio.run( server.start() )
```

### Interchangeable Functions
Every interchangeable function for a server is asynchronous!
```python
async server.lostClient(client)   # Used when a connection is lost

async server.newClient(client)   # Used when a new connection is made

async server.gotData(client, data, metaData)   # Used when the server receives a message

async server.loggedIn(client, user)   # Used when a client logs into an account

async server.downloadStarted(client)   # Used when a download is initiated

async server.downloadStopped(client)   # Used when a download finishes

async server.serverStarted(server)   # Used when the server first starts

async server.blacklisted(addr)   # Called when an address is blacklisted
```


Managing user logins:
```python
import alvaro, asyncio


server = alvaro.Host("localhost", 8888)

async def userLogin(client, user):
    print( "{} has logged in as {}".format(client.addr, user.username) )

server.loggedIn = userLogin

asyncio.run( server.start() )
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

```python
server.blacklistIP("127.0.0.1", bTime=600)
```

Or if you have a `Client` class:

```python
client.blacklist(bTime=600)
```


## Download Monitoring
When a client sends a large amount of data it may take some time to fully download all of its contents. After the length of the client buffer exceeds `server.download_indication_size`, it will execute the `downloadStarted` function. From there, you can monitor the progress of the download as it moves along.

```python
async def downloadStarted(client):
    print("Download started...\n")
    while client.downloading:
        dProg = client.getDownloadProgress()
        sys.stdout.write("\r{}%    ".format( dProg[0]/dProg[1] * 100. ))
        sys.stdout.flush()

server.downloadStarted = downloadStarted
```
The function `getDownloadProgress` for a client returns 2 variables: `( <current_buffer>, <target_buffer> )`. Basically, how much it's downloaded so far and the total amount it's trying to download.

You can modify the `download_indication_size` to execute `downloadStarted` after the buffer for any client reaches which ever amount you specify if the default amount `10240` doesn't feel right for your project.

Download monitoring is enabled by default, but will add another thread to your program. If you're using this library on a much slower device (such as a Raspberry Pi) and this is a concern to you, you can disable it by changing the `_enable_buffer_monitor` in the server or client classes.

```python
server = alvaro.Host("127.0.0.1", 8888)

server._enable_buffer_monitor = False
```


## Saving Server Information
Alvaro also allows you to save important information that you may want to preserve (such as the blacklist or login attempts) and re-load them after the server starts back up again using the `save` and `load` functions.

Using these features:
```python
server.save("My_Server_Info", password="test321", include_users=True)

server.load("My_Server_Info", password="test321")
```

If, for whatever reason, you want the server to save other variables to that file, you can modify the `_save_vars` variable.

The `_save_vars` variable lies within the `Host` class and is a `list` type.
```python
# Default _save_vars value:
self._save_vars = ["blacklist", "loginAttempts"]
```


## Terminal Colors
Servers have the ability to color-code the text that they output - making things a bit easier on the eyes.

This is enabled by default, but you can choose whether or not a server will use this feature by changing the `useTermColors` variable when creating the server.

```python
server = alvaro.Host("127.0.0.1", 8888, useTermColors=True)
```

## Server Logging
When you set the verbose option to `True`, a server will print out information to the terminal using the `server.log` function. You can also use this function to manually log extra information (example shown below)
```python
server.log(
    "My text",
    modifier = "green",
    blinking = False
)
```
The modifiers are taken from the `server.termColors` dictionary. This gives you the following modifier options:
```python
"end": "\033[0m",
"bold": "\033[1m",
"italic": "\033[3m",
"underline": "\033[4m",
"blinking": "\033[5m",
"highlight": "\033[7m",
"red": "\033[31m",
"green": "\033[32m",
"yellow": "\033[33m",
"blue": "\033[34m",
"white": "\033[37m",
"grey_bg": "\033[40m",
"red_bg": "\033[41m",
```

When set to True (default) - but only if verbose is also enabled - text that is printed to the terminal will be color-coded based on what they are telling you.


## Basic Server Variables
```python
host.running  # boolean
# Whether or not the server has been started

host.addr  # string
# The current IP address of the host

host.port  # integer
# The current port of the host

host.clients  # list
# A list containing all connected clients

host.verbose  # boolean
# Whether or not verbose is enabled (prints extra information)

host.loginRequired  # boolean
# If set to True, the server will disconnect clients that do not log in

host.loginTimeout  # float
# The amount of time each client is given to verify themself

host.loginDelay  # float
# The amount of time to intentionally wait before rejection a failed login - helps slow down potential attacks

host.multithreading  # boolean
# Whether or not multi-threading is currently enabled on this host

host.defaultBlacklistTime  # integer OR float
# The default time to blacklist an address for invalid logins, too many attempts, etc

host.loginAttempts  # list
# All recorded login attempts
# Structure: [<time.time()>, <IP_Address|string>], [<time.time()>, <IP_Address|string>], ...

host.blacklistThreshold  # integer
# If too many login attempts are made within this threshold, the address will be blacklisted

host.blacklistLimit  # integer
# The limit to how many times an address can attempt to log into an account and fail

host.useTermColors  # boolean
# If set to "True", the server will change colors of the text it prints to the terminal - easier on the eyes :)
```


## Basic Server Functions
```python
host.newLoop(self, task, finishFunc=None)  # (function, function) - runs new loop asynchronously
host.save(location, password=None, include_users=True)  # (string, string)
host.load(location, password=None)  # (string, string)
host.loadUsers()  # First, set the "host.userPath" variable to your directory
host.saveUsers()
host.addUser(username, password=None)  # (string, string)
host.log(text, modifier=None, blinking=False)  # (string, string, boolean)

async host.blacklistIP(addr, bTime=None)  # "bTime" is equal to the amount of seconds to blacklist for
async host.start(useSSL=False, sslCert=None, sslKey=None, buffer_limit=65536, ssl_timeout=3)
# (boolean, string, string, integer, float/integer)
```


## Basic Connection Functions
```python
client.getDownloadProgress()
client.sendData(data, metaData=None, enc=True)  # (string, dictionary, boolean)
client.disconnect()
client.blacklist(bTime=600)  # (integer/float)
client.logout()
```