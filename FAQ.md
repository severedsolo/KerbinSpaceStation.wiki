# KerbinSpaceStation
A contract pack for KSP, designed to replace the current Space Station Missions

##**FAQ**

Q) **Why am I not getting "Launch a Station Contracts?**

A) Do you meet the requirements? For a station contract to work you must 
  - have no stations in orbit of that planet
  - have the following unlocked: 
    - Science Lab (station science or stock), 
    - docking ports (any) 
    - Power generation (supports Near Future Electrical).

Q) **Why can I not complete the "Launch a Station Contract"**

A) The contract needs the following: 
  - Space for 4 Kerbals (filled or not, but it would be better for you if not), 
  - a docking port, 
  - a science lab, 
  - a power source
  - The Vessel type must be Station. This is the one people usually struggle with. Right click your command part while In-Flight and click "Rename Vessel", then select Station. This is VERY important to make other missions generate. Keep your vessel as a station, even if the game tries to change it.
  
Q) **I've done all that, but I still can't make it work.**

A) Then feel free to post on the thread/raise a github issue. PLEASE ensure you mention you have read the FAQ, or I am likely to ignore you.

Q) **Is it safe to update from Version A to Version B?**

A) I use [Semantic Versioning](https://semver.org). In short, if the first number doesn't change, it's probably safe to upgrade. If it does, then make sure you don't have any active contracts. So 1.0.3 to 2.0 **would** be a game breaking change. but 2.0 to 2.1 would not be.

Q) **Will Bases and Stations work with x mod?**

A) Probably. If mods use stock part modules, or ones from the [supported mods](http://forum.kerbalspaceprogram.com/index.php?/topic/102390-10511x-contract-pack-bases-and-stations-322-010616-formerly-kerbin-space-station/) then it will work. If it doesn't, then I'm usually happy to add it. The only mod part I'm aware of that is explicity NOT supported is the USI Core Nuclear Reactors, because they use the same stock part module as ISRU so B&S would recognise ISRU as a power source (which is silly).