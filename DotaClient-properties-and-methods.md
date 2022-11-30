### **Properties**

[ProfileCard](https://github.com/ZikqJesus/Dota2API/blob/main/DotaAPI/utils/Player.cs) profile - last profile got by GetDotaProfile()


CMsgDOTAMatch Match - last match data got by GetMatchDetails() (later will make mine class)

***

### **Methods**
Connect() -> null **-** connect to steam

GetMatchDetails(uint match_id) -> null **-** get a match details ( returns nothing because it is put in the property, check **properties**)

GetDotaProfile(uint account_id) -> [ProfileCard](https://github.com/ZikqJesus/Dota2API/blob/main/DotaAPI/utils/Player.cs) **-** get a profile data. 

CreateLobby(string name, [string password=""], [[Gamemodes](https://github.com/ZikqJesus/Dota2API/blob/main/DotaAPI/enums/Gamemodes.cs) gamemode=Gamemodes.AP], [[Regions](https://github.com/ZikqJesus/Dota2API/blob/main/DotaAPI/enums/Regions.cs) region=Regions.STOCKHOLM]

LeaveLobby() **-** leave the lobby

InviteToLobby(ulong steam_id) **-** invite to lobby

JoinTeam([DotaTeam](https://github.com/ZikqJesus/Dota2API/blob/main/DotaAPI/enums/DotaTeams.cs) team, [uint slot=1]) **-** join to another team

LaunchLobby() **-** launch current lobby 