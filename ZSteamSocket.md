### void RegisterGlobalCallbacks()

### void UnregisterGlobalCallbacks()

### void OnStatusChanged(SteamNetConnectionStatusChangedCallback_t data)

### [ZSteamSocket](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZSteamSocket) FindSocket(HSteamNetConnection con)

### void Dispose()

### void Close()

### bool StartHost()

### void OnNewConnection(HSteamNetConnection con)

### void QueuePendingConnection(HSteamNetConnection con)

### ISocket Accept()

### bool IsConnected()

### void Send([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### bool Flush()

### void SendQueuedPackages()

### void UpdateAllSockets(float dt)

### void Update(float dt)

### [ZSteamSocket](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZSteamSocket) GetListner()

### [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) Recv()

### string GetEndPointString()

### string GetHostName()

### CSteamID GetPeerID()

### bool IsHost()

### int GetSendQueueSize()

### int GetCurrentSendRate()

### void GetConnectionQuality(float localQuality, float remoteQuality, int ping, float outByteSec, float inByteSec)

### void GetAndResetStats(int totalSent, int totalRecv)

### bool GotNewData()

### int GetHostPort()

### void SetDataPort(int port)

### void VersionMatch()