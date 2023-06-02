### void ClientConnect()

### void InitRemotePlayer(PlayFabPlayer remotePlayer)

### void OnRemotePlayerSessionFound(PlayFabMatchmakingServerData serverData)

### void OnRemotePlayerNotFound([ZPLayFabMatchmakingFailReason](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPLayFabMatchmakingFailReason) failReason)

### void CheckReestablishConnection(Byte[] maybeCompressedBuffer)

### void ResetAll()

### void OnDataMessageReceived(Object sender, PlayFabPlayer from, Byte[] compressedBuffer)

### void OnDataMessageReceivedCont(Byte[] buffer)

### void ProcessAck(uint32 msgId)

### void TryDeliverOutOfOrder()

### void InternalReceive([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### void SendAck(uint32 nextMsgId)

### void SetMsgType(Byte[] payload, byte t)

### void SetMsgId(Byte[] payload, uint32 id)

### uint32 GetMsgId(Byte[] buffer)

### byte GetMsgType(Byte[] buffer)

### void DelayedInit()

### void OnNetworkJoined(Object sender, string networkId)

### void OnRemotePlayerJoined(Object sender, PlayFabPlayer player)

### void Connect(PlayFabPlayer remotePlayer)

### bool PartyResetInProgress()

### void CancelResetParty()

### void InternalSend(Byte[] payload)

### void InternalSendCont(Byte[] compressedPayload)

### void ResetPartyTimeout()

### void ScheduleResetParty()

### void Dispose()

### void Update(float dt)

### void LateUpdate()

### bool IsConnected()

### void VersionMatch()

### void Send([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg, byte messageType)

### void Send([ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) pkg)

### [ZPackage](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZPackage) Recv()

### void CheckRetransmit()

### void DoRetransmit(bool canKickstart)

### bool CanKickstartRatelimit()

### void KickstartAfterRecovery()

### void TryKickstartAfterRecovery()

### int GetSendQueueSize()

### int GetCurrentSendRate()

### void StartHost()

### bool IsHost()

### bool GotNewData()

### string GetEndPointString()

### ISocket Accept()

### int GetHostPort()

### bool Flush()

### string GetHostName()

### void Close()

### void LostConnection(PlayFabPlayer player)

### void QueueConnection(PlayFabPlayer player)

### void DestroyListenSocket()

### uint32 NumSockets()

### void UpdateAllSockets(float dt)

### void LateUpdateAllSocket()