### void ResetSectorArray()

### void ShutDown()

### void PrepareSave()

### void SaveAsync(BinaryWriter writer)

### void Load(BinaryReader reader, int version)

### void RemoveOldGeneratedZDOS()

### void CapDeadZDOList()

### ZDO CreateNewZDO(Vector3 position)

### [ZDO]() CreateNewZDO(ZDOID uid, Vector3 position)

### void AddToSector(ZDO zdo, Vector2i sector)

### void ZDOSectorInvalidated(ZDO zdo)

### void RemoveFromSector(ZDO zdo, Vector2i sector)

### ZDO GetZDO(ZDOID id)

### void AddPeer(ZNetPeer netPeer)

### void RemovePeer(ZNetPeer netPeer)

### ZDOPeer FindPeer(ZNetPeer netPeer)

### ZDOPeer FindPeer(ZRpc rpc)

### void Update(single dt)

### void UpdateStats(single dt)

### void SendZDOToPeers(single dt)

### void SendZDOToPeers2(single dt)

### void FlushClientObjects()

### void ReleaseZDOS(single dt)

### bool IsInPeerActiveArea(Vector2i sector, int64 uid)

### void ReleaseNearbyZDOS(Vector3 refPosition, int64 uid)

### void DestroyZDO(ZDO zdo)

### void SendDestroyed()

### void RPC_DestroyZDO(int64 sender, ZPackage pkg)

### void HandleDestroyedZDO(ZDOID uid)

### void SendAllZDOs(ZDOPeer peer)

### bool SendZDOs(ZDOPeer peer, bool flush)

### void RPC_ZDOData(ZRpc rpc, ZPackage pkg)

### void FindSectorObjects(Vector2i sector, int area, int distantArea, List<ZDO> sectorObjects, List<ZDO> distantSectorObjects)

### void FindSectorObjects(Vector2i sector, int area, List<ZDO> sectorObjects)

### void CreateSyncList(ZDOPeer peer, List<ZDO> toSync)

### void AddForceSendZdos(ZDOPeer peer, List<ZDO> syncList)

### int ServerSendCompare(ZDO x, ZDO y)

### void ServerSortSendZDOS(List<ZDO> objects, Vector3 refPos, ZDOPeer peer)

### int ClientSendCompare(ZDO x, ZDO y)

### void ClientSortSendZDOS(List<ZDO> objects, ZDOPeer peer)

### void PrintZdoList(List<ZDO> zdos)

### void AddDistantObjects(ZDOPeer peer, int maxItems, List<ZDO> toSync)

### int64 GetMyID()

### int SectorToIndex(Vector2i s)

### void FindObjects(Vector2i sector, List<ZDO> objects)

### void FindDistantObjects(Vector2i sector, List<ZDO> objects)

### void RemoveOrphanNonPersistentZDOS()

### bool IsPeerConnected(int64 uid)

### void GetAllZDOsWithPrefab(string prefab, List<ZDO> zdos)

### bool InvalidZDO(ZDO zdo)

### bool GetAllZDOsWithPrefabIterative(string prefab, List<ZDO> zdos, int index)

### List<ZDO> GetSaveClone()

### int NrOfObjects()

### int GetSentZDOs()

### int GetRecvZDOs()

### void GetAverageStats(single sentZdos, single recvZdos)

### int GetClientChangeQueue()

### void RequestZDO(ZDOID id)

### void RPC_RequestZDO(int64 sender, ZDOID id)

### ZDOPeer GetPeer(int64 uid)

### void ForceSendZDO(ZDOID id)

### void ForceSendZDO(int64 peerID, ZDOID id)

### void ClientChanged(ZDOID id)