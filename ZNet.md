### void UpdatePlayerList()

### void SendPlayerList()

### void RPC_PlayerList(ZRpc rpc, ZPackage pkg)

### List<PlayerInfo> GetPlayerList()

### void GetOtherPublicPlayers(List<PlayerInfo> playerList)

### int GetNrOfPlayers()

### void GetNetStats(single localQuality, single remoteQuality, int ping, single outByteSec, single inByteSec)

### void SetNetTime(double time)

### DateTime GetTime()

### single GetWrappedDayTimeSeconds()

### double GetTimeSeconds()

### ConnectionStatus GetConnectionStatus()

### bool HasBadConnection()

### single GetServerPing()

### ZNetPeer GetServerPeer()

### ZRpc GetServerRPC()

### List<ZNetPeer> GetPeers()

### void RemotePrint(ZRpc rpc, string text)

### void RPC_RemotePrint(ZRpc rpc, string text)

### void Kick(string user)

### void RPC_Kick(ZRpc rpc, string user)

### void RPC_Kicked(ZRpc rpc)

### void InternalKick(string user)

### void InternalKick(ZNetPeer peer)

### bool IsAllowed(string hostName, string playerName)

### void Ban(string user)

### void RPC_Ban(ZRpc rpc, string user)

### void InternalBan(ZRpc rpc, string user)

### void Unban(string user)

### void RPC_Unban(ZRpc rpc, string user)

### void InternalUnban(ZRpc rpc, string user)

### void PrintBanned()

### void RPC_PrintBanned(ZRpc rpc)

### void InternalPrintBanned(ZRpc rpc)

### string ServerPasswordSalt()

### void SetExternalError(ConnectionStatus error)

### void Awake()

### void Start()

### string GetServerIP()

### string LocalIPAddress()

### string GetPublicIP()

### void OnSteamServerRegistered(bool success)

### void Shutdown()

### void StopAll()

### void OnDestroy()

### ZNetPeer Connect(ISocket socket)

### void Connect(string remotePlayerId)

### void Connect(CSteamID hostID)

### void Connect(SteamNetworkingIPAddr host)

### void Connect(string host, int port)

### void UpdateClientConnector(single dt)

### void OnNewConnection(ZNetPeer peer)

### void RPC_ServerHandshake(ZRpc rpc)

### void UpdatePassword()

### bool InPasswordDialog()

### void RPC_ClientHandshake(ZRpc rpc, bool needPassword, string serverPasswordSalt)

### void OnPasswordEnter(string pwd)

### void OnPasswordOk()

### void SendPeerInfo(ZRpc rpc, string password)

### void RPC_PeerInfo(ZRpc rpc, ZPackage pkg)

### void SendDisconnect()

### void SendDisconnect(ZNetPeer peer)

### void RPC_Disconnect(ZRpc rpc)

### void RPC_Error(ZRpc rpc, int error)

### bool IsConnected(int64 uid)

### void ClearPlayerData(ZNetPeer peer)

### void Disconnect(ZNetPeer peer)

### void FixedUpdate()

### void Update()

### void LateUpdate()

### void UpdateNetTime(single dt)

### void UpdateBanList(single dt)

### void CheckWhiteList()

### bool IsSaving()

### void ConsoleSave()

### void RPC_Save(ZRpc rpc)

### bool ListContainsId(SyncedList list, string id)

### void Save(bool sync)

### World GetWorldIfIsHost()

### void SendPeriodicData(single dt)

### void SendNetTime()

### void RPC_NetTime(ZRpc rpc, double time)

### void RPC_RefPos(ZRpc rpc, Vector3 pos, bool publicRefPos)

### void UpdatePeers(single dt)

### void CheckForIncommingServerConnections()

### ZNetPeer GetPeerByPlayerName(string name)

### ZNetPeer GetPeerByHostName(string endpoint)

### ZNetPeer GetPeer(int64 uid)

### ZNetPeer GetPeer(ZRpc rpc)

### List<ZNetPeer> GetConnectedPeers()

### void SaveWorld(bool sync)

### void UpdateSave()

### void SaveWorldThread()

### bool ConsiderAutoBackup(string path, FileSource source, DateTime now)

### void LoadWorld()

### bool CheckDataVersion(BinaryReader reader, int version)

### int GetHostPort()

### int64 GetUID()

### int64 GetWorldUID()

### string GetWorldName()

### void SetCharacterID(ZDOID id)

### void RPC_CharacterID(ZRpc rpc, ZDOID characterID)

### void SetPublicReferencePosition(bool pub)

### bool IsReferencePositionPublic()

### void SetReferencePosition(Vector3 pos)

### Vector3 GetReferencePosition()

### List<ZDO> GetAllCharacterZDOS()

### int GetPeerConnections()

### ZNat GetZNat()

### void SetServer(bool server, bool openServer, bool publicServer, string serverName, string password, World world)

### string HashPassword(string password, string salt)

### void ResetServerHost()

### bool HasServerHost()

### void SetServerHost(string remotePlayerId)

### void SetServerHost(uint64 serverID)

### void SetServerHost(string host, int port, OnlineBackendType backend)

### string GetServerString(bool includeBackend)

### bool IsServer()

### bool IsDedicated()