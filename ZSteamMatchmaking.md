### void Initialize()

### Byte[] RequestSessionTicket()

### void ReleaseSessionTicket()

### bool VerifySessionTicket(Byte[] ticket, CSteamID steamID)

### void OnAuthSessionTicketResponse(GetAuthSessionTicketResponse_t data)

### void OnSteamServersConnected(SteamServersConnected_t data)

### void OnSteamServersDisconnected(SteamServersDisconnected_t data)

### void OnSteamServersConnectFail(SteamServerConnectFailure_t data)

### void OnChangeServerRequest(GameServerChangeRequested_t data)

### void OnJoinRequest(GameLobbyJoinRequested_t data)

### IPAddress FindIP(string host)

### bool ResolveIPFromAddrString(string addr, steamnetworkingipaddr destination)

### void QueueServerJoin(string addr)

### void OnJoinServerRespond(gameserveritem_t serverData)

### void OnJoinServerFailed()

### bool TryGetLobbyData(CSteamID lobbyID)

### void QueueLobbyJoin(CSteamID lobbyID)

### void OnLobbyDataUpdate(LobbyDataUpdate_t data)

### void RegisterServer(string name, bool password, string gameVersion, uint32 networkVersion, bool publicServer, string worldName, ServerRegistered serverRegisteredCallback)

### void OnLobbyCreated(LobbyCreated_t data, bool ioError)

### void OnLobbyEnter(LobbyEnter_t data, bool ioError)

### void UnregisterServer()

### void RequestServerlist()

### void StopServerListing()

### void RequestFriendGames()

### void RequestPublicLobbies()

### void RequestDedicatedServers()

### void OnLobbyMatchList(LobbyMatchList_t data, bool ioError)

### ServerStatus GetLobbyServerData(CSteamID lobbyID)

### string KnownBackendsString()

### void GetServers(List\<ServerStatus\> allServers)

### void FilterServers(List\<ServerStatus\> input, List\<ServerStatus\> allServers)

### bool CheckIfOnline(ServerJoinData dataToMatchAgainst, serverstatus status)

### bool GetJoinHost(serverjoindata joinData)

### void OnServerResponded(HServerListRequest request, int iServer)

### void OnServerFailedToRespond(HServerListRequest request, int iServer)

### void OnRefreshComplete(HServerListRequest request, EMatchMakingServerResponse response)

### void SetNameFilter(string filter)

### void SetFriendFilter(bool enabled)

### int GetServerListRevision()

### int GetTotalNrOfServers()

### void set_IsRefreshing(bool value)

### void <QueueLobbyJoin>b__19_1()