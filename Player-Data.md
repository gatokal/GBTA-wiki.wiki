Player data is stored in `/config/PlayerData.yml`
It is stored this way on purpose instead of as NBT or a proprietary binary format to allow for the server owner to edit and customize experience data while the server is offline.

It is not recommended to edit config files while the server is online, as the mod keeps an open handle on every file while the server is running, which can interfere with the synchronized locks (similar to mutex locks in c++. [learn about dekker's algorithm here](https://www.youtube.com/watch?v=MqnpIwN7dz0)). Also, it won't do anything anyway because the file is only read on initialization. The server must be shut down to make manual changes to this file, as your changes will be overwritten when data is saved (every 5 minutes and on shutdown). It is instead recommended to use commands to edit skill data while the server is online.

### An example of PlayerData.yml
```yaml
abcdefgh-1234-5678-ijkl-mnopqrstuvwxy:
  name: FumoNeko
  skills:
    excavation:
      level: 53
      xp: 360
```

On initialization, player data is loaded into the server into a "global" hashmap that keeps a handle of the player object passed to it from an injected mixin, which, for now, only serves to grab the player's UUID and to send private chat messages to the player on level up. In addition, the skill objects for each player's skills are also stored in this hashmap for in-memory editing.

According to `/config/config.yml`, a variable called SaveInterval dictates the time it takes for a save action to happen, which writes the current experience values in each player's skill objects to PlayerData.yml, which by default occurs every 300 seconds (5 minutes).

A mixin also exists for the server shutting down, which tells the mod to save all the data before the server shuts down. There are also additional protections (like writing temp files) to prevent crashes from corrupting data while the program still has an open handle on the file. Be aware that crashes and unexpected errors can still cause data loss. Always back up your data!