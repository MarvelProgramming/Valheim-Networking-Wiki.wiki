### void UpdatePlayerList()

### void SendPlayerList()

### void RPC_PlayerList([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### List\<PlayerInfo\> GetPlayerList()

### void GetOtherPublicPlayers(List\<PlayerInfo\> playerList)

### int GetNrOfPlayers()

### void GetNetStats(float localQuality, float remoteQuality, int ping, float outByteSec, float inByteSec)

### void SetNetTime(double time)

### DateTime GetTime()

### float GetWrappedDayTimeSeconds()

### double GetTimeSeconds()

### ConnectionStatus GetConnectionStatus()

### bool HasBadConnection()

### float GetServerPing()

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetServerPeer()

### [ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) GetServerRPC()

### List\<[ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer)\> GetPeers()

### void RemotePrint([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string text)

### void RPC_RemotePrint([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string text)

### void Kick(string user)

### void RPC_Kick([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string user)

### void RPC_Kicked([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### void InternalKick(string user)

### void InternalKick([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### bool IsAllowed(string hostName, string playerName)

### void Ban(string user)

### void RPC_Ban([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string user)

### void InternalBan([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string user)

### void Unban(string user)

### void RPC_Unban([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string user)

### void InternalUnban([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string user)

### void PrintBanned()

### void RPC_PrintBanned([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### void InternalPrintBanned([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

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

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) Connect(ISocket socket)

### void Connect(string remotePlayerId)

### void Connect(CSteamID hostID)

### void Connect(SteamNetworkingIPAddr host)

### void Connect(string host, int port)

### void UpdateClientConnector(float dt)

### void OnNewConnection([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### void RPC_ServerHandshake([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### void UpdatePassword()

### bool InPasswordDialog()

### void RPC_ClientHandshake([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, bool needPassword, string serverPasswordSalt)

### void OnPasswordEnter(string pwd)

### void OnPasswordOk()

### void SendPeerInfo([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, string password)

### void RPC_PeerInfo([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void SendDisconnect()

### void SendDisconnect([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### void RPC_Disconnect([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### void RPC_Error([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, int error)

### bool IsConnected(long uid)

### void ClearPlayerData([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### void Disconnect([ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) peer)

### void FixedUpdate()

### void Update()

### void LateUpdate()

### void UpdateNetTime(float dt)

### void UpdateBanList(float dt)

### void CheckWhiteList()

### bool IsSaving()

### void ConsoleSave()

### void RPC_Save([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### bool ListContainsId(SyncedList list, string id)

### void Save(bool sync)

### World GetWorldIfIsHost()

### void SendPeriodicData(float dt)

### void SendNetTime()

### void RPC_NetTime([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, double time)

### void RPC_RefPos([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, Vector3 pos, bool publicRefPos)

### void UpdatePeers(float dt)

### void CheckForIncommingServerConnections()

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetPeerByPlayerName(string name)

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetPeerByHostName(string endpoint)

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetPeer(long uid)

### [ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer) GetPeer([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc)

### List\<[ZNetPeer](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetPeer)\> GetConnectedPeers()

### void SaveWorld(bool sync)

### void UpdateSave()

### void SaveWorldThread()

### bool ConsiderAutoBackup(string path, FileSource source, DateTime now)

### void LoadWorld()

### bool CheckDataVersion(BinaryReader reader, int version)

### int GetHostPort()

### long GetUID()

### long GetWorldUID()

### string GetWorldName()

### void SetCharacterID([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void RPC_CharacterID([ZRpc](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZRpc) rpc, [ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) characterID)

### void SetPublicReferencePosition(bool pub)

### bool IsReferencePositionPublic()

### void SetReferencePosition(Vector3 pos)

### Vector3 GetReferencePosition()

### List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> GetAllCharacterZDOS()

### int GetPeerConnections()

### [ZNat](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNat) GetZNat()

### void SetServer(bool server, bool openServer, bool publicServer, string serverName, string password, World world)

### string HashPassword(string password, string salt)

### void ResetServerHost()

### bool HasServerHost()

### void SetServerHost(string remotePlayerId)

### void SetServerHost(ulong serverID)

### void SetServerHost(string host, int port, OnlineBackendType backend)

### string GetServerString(bool includeBackend)

### bool IsServer()

### bool IsDedicated()