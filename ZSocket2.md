### TcpClient CreateSocket()

### void ConfigureSocket(TcpClient socket)

### void Dispose()

### void Close()

### IPEndPoint GetEndPoint(string host, int port)

### bool StartHost(int port)

### bool BindSocket(int startPort, int endPort)

### void BeginReceive()

### void PkgSizeReceived(IAsyncResult res)

### void PkgReceived(IAsyncResult res)

### ISocket Accept()

### bool IsConnected()

### void Send([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void PkgSent(IAsyncResult res)

### [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) Recv()

### string GetEndPointString()

### string GetHostName()

### IPEndPoint GetEndPoint()

### bool IsPeer(string host, int port)

### bool IsHost()

### int GetHostPort()

### int GetSendQueueSize()

### bool IsSending()

### bool GotNewData()

### bool Flush()

### int GetCurrentSendRate()

### int GetAverageSendRate()

### void VersionMatch()