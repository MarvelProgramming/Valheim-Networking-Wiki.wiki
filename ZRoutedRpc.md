### void SetUID(long uid)

### void AddPeer([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### void RemovePeer([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetPeer(long uid)

### void InvokeRoutedRPC(long targetPeerID, string methodName, Object[] parameters)

### void InvokeRoutedRPC(string methodName, Object[] parameters)

### long GetServerPeerID()

### void InvokeRoutedRPC(long targetPeerID, [ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) targetZDO, string methodName, Object[] parameters)

### void RouteRPC([RoutedRPCData](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/RoutedRPCData) rpcData)

### void RPC_RoutedRPC([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void HandleRoutedRPC([RoutedRPCData](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/RoutedRPCData) data)

### void Register(string name, Action`1[Int64] f)

### void Register(string name, Action`2[Int64,T] f)

### void Register(string name, Action`3[Int64,T,U] f)

### void Register(string name, Action`4[Int64,T,U,V] f)

### void Register(string name, Method[T,U,V,B] f)

### void Register(string name, Method[T,U,V,B,K] f)