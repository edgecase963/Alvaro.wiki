# Alvaro Client Usage
Alvaro clients are also very easy to use.

```python
import alvaro, asyncio, threading

client = alvaro.Client()

t = lambda: asyncio.run( client.connect("localhost", 8888) )

clientThread = threading.Thread( target = t )
clientThread.start()

c = client.waitForConnection( timeout=6 )

if c:
    print("Connected!")
```
The `threading` library isn't required, but `client.connect()` is a blocking function. Asyncio is required to run servers and clients in Alvaro, but this is easy to implement into your code.

Getting data with a client is easy too
```python
def gotMessage(client, data, metaData):
    print( "Got Message: {}".format(data) )

client.gotData = gotMessage
```

Other interchangeable functions for a client:
* `madeConnection()`
* `lostConnection()`
* `loggedIn()`
* `gotData(client, data, metaData)`
* `downloadStarted()`
* `downloadStopped()`


### Meta-Data
Alvaro has the ability to transfer `metaData` between nodes. This allows you to send extra chunks of information about data _with_ the data you are sending.

MetaData comes in the form of a dictionary variable and lets you describe what type of information you are sending and/or send extra bits of information alongside your data. This helps immensely with efficiency.

```python
meta = {"From Client?": True,
        "Is Alive?": True}

client.sendData("My data", metaData=meta)
```
Your meta-data will automatically be formatted to fit the type of variable that it holds while transmitting. Meaning it doesn't matter whether your send a string, integer, float or boolean variable as a meta-data variable, it will come across to the other side as the same type of variable.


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