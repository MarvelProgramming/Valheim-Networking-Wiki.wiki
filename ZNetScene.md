### void Awake()

### void OnDestroy()

### void Shutdown()

### void AddInstance([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo, [ZNetView](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetView) nview)

### bool IsPrefabZDOValid([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### GameObject CreateObject([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### void Destroy(GameObject go)

### GameObject GetPrefab(int hash)

### GameObject GetPrefab(string name)

### int GetPrefabHash(GameObject go)

### bool IsAreaReady(Vector3 point)

### bool InLoadingScreen()

### void CreateObjects(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> currentNearObjects, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> currentDistantObjects)

### void CreateObjectsSorted(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> currentNearObjects, int maxCreatedPerFrame, int created)

### int ZDOCompare([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) x, [ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) y)

### void CreateDistantObjects(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> objects, int maxCreatedPerFrame, int created)

### void OnZDODestroyed([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### void RemoveObjects(List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> currentNearObjects, List\<[ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO)\> currentDistantObjects)

### [ZNetView](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZNetView) FindInstance([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### bool HaveInstance([ZDO](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDO) zdo)

### GameObject FindInstance([ZDOID](https://github.com/MarvelProgramming/Valheim-Networking-Wiki/wiki/ZDOID) id)

### void Update()

### void CreateDestroyObjects()

### bool InActiveArea(Vector2i zone, Vector3 refPoint)

### bool InActiveArea(Vector2i zone, Vector2i refCenterZone)

### bool OutsideActiveArea(Vector3 point)

### bool OutsideActiveArea(Vector3 point, Vector3 refPoint)

### bool HaveInstanceInSector(Vector2i sector)

### int NrOfInstances()

### void SpawnObject(Vector3 pos, Quaternion rot, GameObject prefab)

### List\<String\> GetPrefabNames()

### void RPC_SpawnObject(long spawner, Vector3 pos, Quaternion rot, int prefabHash)