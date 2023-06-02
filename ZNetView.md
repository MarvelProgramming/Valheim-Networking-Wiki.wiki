### void Awake()

### void SetLocalScale(Vector3 scale)

### void OnDestroy()

### void SetPersistent(bool persistent)

### string GetPrefabName()

### void Destroy()

### bool IsOwner()

### bool HasOwner()

### void ClaimOwnership()

### ZDO GetZDO()

### bool IsValid()

### void ResetZDO()

### void Register(string name, Action`1[Int64] f)

### void Register(string name, Action`2[Int64,T] f)

### void Register(string name, Action`3[Int64,T,U] f)

### void Register(string name, Action`4[Int64,T,U,V] f)

### void Register(string name, Method[T,U,V,B] f)

### void Unregister(string name)

### void HandleRoutedRPC(RoutedRPCData rpcData)

### void InvokeRPC(int64 targetID, string method, Object[] parameters)

### void InvokeRPC(string method, Object[] parameters)

### Object[] Deserialize(int64 callerID, ParameterInfo[] paramInfo, ZPackage pkg)

### void StartGhostInit()

### void FinishGhostInit()