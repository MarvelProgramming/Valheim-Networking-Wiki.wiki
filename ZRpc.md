### void Dispose()

### ISocket GetSocket()

### ErrorCode Update(float dt)

### void UpdatePing(float dt)

### void ReceivePing([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) package)

### float GetTimeSinceLastPing()

### bool IsConnected()

### void HandlePackage([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) package)

### void Register(string name, Method f)

### void Register(string name, Action`2[[ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc),T] f)

### void Register(string name, Action`3[[ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc),T,U] f)

### void Register(string name, Action`4[[ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc),T,U,V] f)

### void Register(string name, Method[T,U,V,W] f)

### void Unregister(string name)

### void Invoke(string method, Object[] parameters)

### void SendPackage([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void Serialize(Object[] parameters, [zpackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/zpackage) pkg)

### Object[] Deserialize([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, ParameterInfo[] paramInfo, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void Deserialize(ParameterInfo[] paramInfo, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg, list\<object\> parameters)

### void SetLongTimeout(bool enable)