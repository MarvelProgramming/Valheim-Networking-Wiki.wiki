### void SetUID(int64 uid)

### void AddPeer(ZNetPeer peer)

### void RemovePeer(ZNetPeer peer)

### ZNetPeer GetPeer(int64 uid)

### void InvokeRoutedRPC(int64 targetPeerID, string methodName, Object[] parameters)

### void InvokeRoutedRPC(string methodName, Object[] parameters)

### int64 GetServerPeerID()

### void InvokeRoutedRPC(int64 targetPeerID, ZDOID targetZDO, string methodName, Object[] parameters)

### void RouteRPC(RoutedRPCData rpcData)

### void RPC_RoutedRPC(ZRpc rpc, ZPackage pkg)

### void HandleRoutedRPC(RoutedRPCData data)

### void Register(string name, Action`1[Int64] f)

### void Register(string name, Action`2[Int64,T] f)

### void Register(string name, Action`3[Int64,T,U] f)

### void Register(string name, Action`4[Int64,T,U,V] f)

### void Register(string name, Method[T,U,V,B] f)

### void Register(string name, Method[T,U,V,B,K] f)