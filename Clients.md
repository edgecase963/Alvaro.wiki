# Alvaro Client Usage
Alvaro clients are also very easy to use.

```python
import alvaro, asyncio, threading

client = alvaro.Client()

t = lambda: asyncio.run(
    client.connect(
        "localhost",
        8888,
        login=(None, None)  # (<username>, <password>)
    )
)

clientThread = threading.Thread( target = t )
clientThread.start()

c = client.waitForConnection( timeout=6 )

if c:
    print("Connected!")
```
If you need to log in, you can use `logged_in = client.waitForLogin(timeout=6)` function. `logged_in` will be a boolean variable representing whether or not the login was successful.

The `threading` library isn't required, but `client.connect()` is a blocking function. Asyncio is required to run servers and clients in Alvaro, but this is easy to implement into your code.

Default client variables:
```python
alvaro.Client(
    multithreading = False,
    verbose = False
)
```
When `multithreading` is set to True, Alvaro will use the `client.newLoop` function to execute each interchangeable function.

Getting data with a client is easy too
```python
async def gotMessage(data, metaData):
    print( "Got Message: {}".format(data) )

client.gotData = gotMessage
```

### Interchangeable Functions
Each interchangeable function for a client is asynchronous
```python
async client.madeConnection()
async client.lostConnection()
async client.loggedIn()
async client.gotData(data, metaData)
async client.downloadStarted()
async client.downloadStopped()
```


### Meta-Data
Alvaro has the ability to transfer `metaData` between nodes. This allows you to send extra chunks of information about data _with_ the data you are sending.

*No variable in either the `data` field or the `metaData` field should be a set!*

MetaData comes in the form of a dictionary variable and lets you describe what type of information you are sending and/or send extra bits of information alongside your data. This helps immensely with efficiency.

```python
meta = {"From Client?": True,
        "Is Alive?": True}

client.sendData("My data", metaData=meta)
```
Your meta-data will automatically be formatted to fit the type of variable that it holds while transmitting. Meaning it doesn't matter whether your send a string, integer, float or boolean variable as a meta-data variable, it will come across to the other side as the same type.


### SSL Client Usage
```python
import alvaro, asyncio
from threading import Thread

client = alvaro.Client()

t = lambda: asyncio.run(
    client.connect("localhost", 8888,
        useSSL=True,
        sslCert="my_cert.crt")
    )

cThread = Thread( target = t )
cThread.start()

c = client.waitForConnection( timeout=6 )
```

It is necessary to activate SSL with your client if the server uses SSL


## Download Monitoring
When a server sends a large amount of data it may take some time to fully download all of its contents. After the length of the buffer exceeds `client.download_indication_size`, it will execute the `downloadStarted` function. From there, you can monitor the progress of the download as it moves along.

```python
async def downloadStarted():
    print("Download started...\n")
    while client.downloading:
        dProg = client.getDownloadProgress()
        sys.stdout.write("\r{}%    ".format( dProg[0]/dProg[1] * 100. ))
        sys.stdout.flush()

client.downloadStarted = downloadStarted
```
The function `getDownloadProgress` for a client returns 2 variables: `( <current_buffer>, <target_buffer> )`. Basically, how much it's downloaded so far and the total amount it's trying to download.

Download monitoring is enabled by default, but will add another thread to your program. If you're using this library on a much slower device (such as a Raspberry Pi) and this is a concern to you, you can disable it by changing the `_enable_buffer_monitor` in the server or client classes.

```python
client = alvaro.Client()

client._enable_buffer_monitor = False
```


## Basic Client Variables
```python
client.connected  # boolean
# Whether or not the client is currently connected

client.hostAddr  # string
# The current IP address of the host - None if not connected

client.hostPort  # integer
# The current port of the host - None if not connected

client.connection_updated  # integer
# The last timestamp of when the connection status was updated

client.login  # (string, string) or (None, None)
# The user login information - both are None if this isn't set (sensitive information)

client.multithreading  # boolean
# Whether or not multi-threading is enabled on this client

client.downloading  # boolean
# Whether or not this client is currently downloading/receiving a file

client.verifiedUser  # boolean
# Whether or not this client is logged in

client.currentUser  # User class
# If the client is not logged in, this variable is `None`

client._usr_enc  # boolean
# Whether or not this client is currently encrypting traffic with the user's password
# You likely won't need this variable
```


## Basic Client Functions
```python
client.disconnect()
client.sendData(data, metaData=None)  # (string, dictionary)
client.waitForConnection(timeout=None)  # (integer/float)
client.waitForLogin(timeout=None)  # (integer/float)
client.getDownloadProgress()
client.newLoop(task, finishFunc=None)  # (function, function) - must be asynchronous
client.setUserEncrypt(newValue)  # (boolean)
```