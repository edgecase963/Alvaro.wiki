# Alvaro server usage

```
# Minimal server
import alvaro, asyncio

server = Alvaro.Host("localhost", 8888)
asyncio.run( server.start() )
```
