### void Awake()

### void SetLocalScale(Vector3 scale)

### void OnDestroy()

### void SetPersistent(bool persistent)

### string GetPrefabName()

### void Destroy()

### bool IsOwner()

### bool HasOwner()

### void ClaimOwnership()

### [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) GetZDO()

### bool IsValid()

### void ResetZDO()

### void Register(string name, Action`1[Int64] f)

### void Register(string name, Action`2[Int64,T] f)

### void Register(string name, Action`3[Int64,T,U] f)

### void Register(string name, Action`4[Int64,T,U,V] f)

### void Register(string name, Method[T,U,V,B] f)

### void Unregister(string name)

### void HandleRoutedRPC([RoutedRPCData](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/RoutedRPCData) rpcData)

### void InvokeRPC(long targetID, string method, Object[] parameters)

### void InvokeRPC(string method, Object[] parameters)

### Object[] Deserialize(long callerID, ParameterInfo[] paramInfo, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void StartGhostInit()

### void FinishGhostInit()