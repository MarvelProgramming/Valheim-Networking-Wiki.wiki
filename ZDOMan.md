### void ResetSectorArray()

### void ShutDown()

### void PrepareSave()

### void SaveAsync(BinaryWriter writer)

### void Load(BinaryReader reader, int version)

### void RemoveOldGeneratedZDOS()

### void CapDeadZDOList()

### [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) CreateNewZDO(Vector3 position)

### [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) CreateNewZDO([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) uid, Vector3 position)

### void AddToSector([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo, Vector2i sector)

### void ZDOSectorInvalidated([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### void RemoveFromSector([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo, Vector2i sector)

### [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) GetZDO([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void AddPeer([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) netPeer)

### void RemovePeer([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) netPeer)

### [ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) FindPeer([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) netPeer)

### [ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) FindPeer([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### void Update(float dt)

### void UpdateStats(float dt)

### void SendZDOToPeers(float dt)

### void SendZDOToPeers2(float dt)

### void FlushClientObjects()

### void ReleaseZDOS(float dt)

### bool IsInPeerActiveArea(Vector2i sector, long uid)

### void ReleaseNearbyZDOS(Vector3 refPosition, long uid)

### void DestroyZDO([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### void SendDestroyed()

### void RPC_DestroyZDO(long sender, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void HandleDestroyedZDO([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) uid)

### void SendAllZDOs([ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer)

### bool SendZDOs([ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer, bool flush)

### void RPC_ZDOData([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void FindSectorObjects(Vector2i sector, int area, int distantArea, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> sectorObjects, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> distantSectorObjects)

### void FindSectorObjects(Vector2i sector, int area, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> sectorObjects)

### void CreateSyncList([ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> toSync)

### void AddForceSendZdos([ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> syncList)

### int ServerSendCompare([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) x, [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) y)

### void ServerSortSendZDOS(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> objects, Vector3 refPos, [ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer)

### int ClientSendCompare([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) x, [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) y)

### void ClientSortSendZDOS(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> objects, [ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer)

### void PrintZdoList(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> zdos)

### void AddDistantObjects([ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) peer, int maxItems, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> toSync)

### long GetMyID()

### int SectorToIndex(Vector2i s)

### void FindObjects(Vector2i sector, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> objects)

### void FindDistantObjects(Vector2i sector, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> objects)

### void RemoveOrphanNonPersistentZDOS()

### bool IsPeerConnected(long uid)

### void GetAllZDOsWithPrefab(string prefab, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> zdos)

### bool InvalidZDO([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### bool GetAllZDOsWithPrefabIterative(string prefab, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> zdos, int index)

### List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> GetSaveClone()

### int NrOfObjects()

### int GetSentZDOs()

### int GetRecvZDOs()

### void GetAverageStats(float sentZdos, float recvZdos)

### int GetClientChangeQueue()

### void RequestZDO([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void RPC_RequestZDO(long sender, [ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### [ZDOPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOPeer) GetPeer(long uid)

### void ForceSendZDO([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void ForceSendZDO(long peerID, [ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void ClientChanged([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)