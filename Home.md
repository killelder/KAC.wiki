Welcome to the KAC wiki!

This is about Unity 3D Games Multiplayers  
  
1. Create a new project  
2. Create a **empty object** named **Network Manager**  
3. in the **Inspector** of **Network Manager**, create **Network Manager** and **Network Manager HUI**  
4. **Network Manager HUB** will automatically tell **Network Manager** which mode to start in  
call NetworkManager.StartClient  
call NetworkManager.StartServer
call NetworkManager.StartHost  
in your code  
在開發階段, 會使用localhost, 但是上線的時候, 會希望玩家自己選擇房間,  
就需要[Network Discovery](https://docs.unity3d.com/2019.2/Documentation/Manual/class-NetworkDiscovery.html)  
Matchmaker service就可以幫玩家找到對應的房間  
  
## Network Manager  
### Spawn Info  
都會有自訂圖案或腳色代表玩家(Player prefabs), 
要先增加**Network Identify**才能在這邊顯現  
必須把該Scene 用到的prefab都註冊進去  
  
### Start Position  
用[Network Start Position](https://docs.unity3d.com/2019.2/Documentation/Manual/class-NetworkStartPosition.html)決定玩家一開始站位  
