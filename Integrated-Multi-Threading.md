## Integrated Multi-Threading
Alvaro also has built-in multithreading support which you can take advantage of for both servers and clients.
To do so, simply run the `newLoop` function with a given task, like so:

```python
import alvaro, asyncio

async def testFunc():
    print("Hello, World!")

server = alvaro.Host("localhost", 8888)
server.newLoop(testFunc)
```
Output:
> Hello, World!

This, unlike a `threading.Thread` thread, will add the given task to the server or client's main loop to be executed.

Note: The function you have assigned should have the `async` tag

The `newLoop` function will create a new asyncio loop and run which ever function you assigned to it in a separate thread. It is also possible to tell Alvaro to automatically run all callbacks, such as `gotData` and `madeConnection` in another thread by changing the `multithreading` variable to `True` in the Host class or Client class:
```python
server = alvaro.Host("localhost", 8888, multithreading=True)

client = alvaro.Client(multithreading=True)
```
Note: The `multithreading` variable is already set as `True` for the Host and `False` for the Client by default.

This tells Alvaro to open a new thread and run the functions you've assigned for receiving data, connecting, logging in, etc.
This could potentially help with speed depending on which device you are using Alvaro on. For smaller devices (such as IoT devices like the Raspberry Pi) it is recommended to keep the `multithreading` variable to `False`. That will tell Alvaro to run all callbacks in the main thread.

Note: When the `multithreading` variable is set to `True`, it does not use asyncio to run functions in another thread. It uses the `threading.Thread` class.

The `newLoop` function for both the `Host` and `Client` classes also provides a `finishFunc` option. This function will be executed once the thread has finished its task.

```python
import alvaro, asyncio

async def testFunc():
    print("Hello, World!")

async def finished():
    print("Finished test!")

serv = alvaro.Host("localhost", 8888)
serv.newLoop(testFunc, finishFunc=finished)
```