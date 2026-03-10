# Using the python API

## Getting started:
1. Installing the library ```pip install "AX25Python @ git+https://github.com/jezza5400-org/AX25Lib.git"```
2. Import AX25Python: ``` from AX25Python import Direwolf, DirewolfConfig ```
3. Create a config: 
```
config = DirewolfConfig()
config.connection_info.host = "127.0.0.1"
config.connection_info.port = 8001

config.packet_info.to_callsign = "NOCALL" # Who you are sending to
config.packet_info.to_ssid = 0
config.packet_info.from_callsign = "NOCALL" # Your Call sign
config.packet_info.from_ssid = 0
```
4. Sending a plane text packet: 

```
direwolf = Direwolf(config)

direwolf.send_packet(0, "Hello world")
```

5. Receive a plane text packet
```
direwolf.on_packet_received(0, lambda payload: print(f"Received packet: {payload}"))
```
