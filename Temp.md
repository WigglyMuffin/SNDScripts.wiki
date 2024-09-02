## `vac_functions.lua` - Function Summary

### Core Functionality

* **`LoadFileCheck()`**
   * Logs confirmation of successful file load.

* **`EnsureFolderExists(folder_path)`**
    * *Example:* `EnsureFolderExists("\\path\\to\\your\\folder")`
    * Creates a folder if it doesn't exist.

* **`InteractAndWait()`**
   * Interacts with target and waits for player availability.

* **`LoginCheck()`**
   * Waits for player readiness after login/zone change.

* **`VNavChecker()`** 
   * Waits for vNav path completion and player availability.

* **`Interact()`**
   * Interacts with the current target without waiting.

* **`AttuneAetheryte()`**
   * Attunes to the targeted Aetheryte or exits menus if already attuned.

* **`IsInParty()`**
   * Checks if the player is in a party.

* **`ZoneCheck(zone_name)`**
    * *Example:* `ZoneCheck("Limsa Lominsa Lower Decks")`
    * Checks if the player is in the specified zone.

* **`Echo(text)`**
    * *Example:* `Echo("meow")`
    * Prints text to chat.

* **`Sleep(time)`**
    * *Example:* `Sleep(0.1)` or `Sleep("0.1")`
    * Pauses script execution for the given time.

* **`ZoneTransitions()`**
   * Waits for zone transition completion and player availability.

### Quest and NPC Interactions

* **`QuestNPC(DialogueType, DialogueConfirm, DialogueOption)`**
    * *Example:* `QuestNPC("SelectYesno"|"CutSceneSelectString", true, 0)`
    * Handles quest NPC interactions with one dialogue option

* **`QuestNPCSingle(dialogue_type, dialogue_confirm, dialogue_option)`**
    * *Example:* `QuestNPCSingle("SelectYesno"|"CutSceneSelectString", true, 0)`
    * Similar to `QuestNPC`, likely for specific scenarios

* **`GetNodeTextLookupUpdate(...)`**
    * *Example:* `GetNodeTextLookupUpdate("_ToDolist",16,3,4)` or `GetNodeTextLookupUpdate("_ToDolist",16,3)`
    * Retrieves text from a UI node (likely for quests)

* **`QuestChecker(target_name, target_distance, get_node_text_type, get_node_text_match)`**
    * *Example:* `QuestChecker(ArcanistEnemies[3], 50, "_ToDoList", "Slay little ladybugs.")`
    * Finds and kills quest targets until complete

* **`NodeScanner(get_node_text_type, get_node_text_match)`**
    * *Example:* `NodeScanner("_ToDoList", "Slay wild dodos.")`
    * Scans UI for matching text and returns location

* **`IsQuestNameAccepted()`**
   * *Needs implementation* - Checks if a quest is accepted.

* **`IsQuestDone(quest_done_name)`**
   * *Needs Excel data* 
    * *Example:* `IsQuestDone("Hallo Halatali")`
   * Checks quest completion.

* **`DoQuest(quest_do_name)`**
   * *Needs Excel data* 
    * *Example:* `DoQuest("Hallo Halatali")`
   * Starts and completes a quest if not done

### Targeting and Combat

* **`FindNearestObject(object_name)`**
    * *Example:* `FindNearestObject("Heckler Imp")`
    * Returns coordinates of the nearest object

* **`TargetNearestEnemy(target_name, radius)`**
    * *Example:* `TargetNearestEnemy("Heckler Imp", 20)`
    * Targets nearest enemy within radius

* **`FindDistanceToObject(object_name)`**
    * *Example:* `FindDistanceToObject("Goblin")`
    * Calculates distance to an object

* **`FindDistanceToPos(pos_x, pos_y, pos_z)`**
    * *Example:* `FindDistanceToPos(x, y, z)`
    * Calculates distance to coordinates

* **`FindAndKillTarget(target_name, radius)`**
    * *Example:* `FindAndKillTarget("Heckler Imp", 20)`
    * Finds and kills target within radius

### Hunting Log

* **`OpenHuntLog(class, rank, show)`**
    * *Example:* `OpenHuntLog(9, 0)` (Defaults to rank 0 if empty)
    * Opens Hunting Log to specified filters

* **`CloseHuntLog()`**
    * Closes the Hunting Log

* **`HuntLogCheck(target_name, class, rank)`**
    * *Example:* `HuntLogCheck("Amalj'aa Hunter", 9, 0)`
    * Checks Hunting Log progress

* **`DoHuntLog(target_name, target_distance, class, rank)`**
    * *Example:* `DoHuntLog("Amalj'aa Hunter", 40, 9, 0)`
    * Automates Hunting Log completion

### Teleporting and Movement

* **`Teleporter(location, tp_kind)`**
    * *Example:* `Teleporter("Limsa", "tp")` or `Teleporter("gc", "li")` or `Teleporter("Vesper", "item")`
    * Teleports using Aetheryte or Lifestream

* **`UseItemTeleport(location)`**
    * *Example:* `UseItemTeleport("Maelstrom")`
    * Teleports using an Aetheryte Ticket

* **`Mount(mount_name)`**
    * *Example:* `Mount("SDS Fenrir")`
    * Mounts specified mount or Company Chocobo

* **`LogOut()`**
   * Logs the player out

* **`Movement(x_position, y_position, z_position, range)`**
    * *Example:* `Movement(674.92, 19.37, 436.02)` or `Movement(674.92, 19.37, 436.02, 15)`
    * Moves to coordinates

* **`PathToObject(path_object_name, range)`**
    * *Example:* `PathToObject("First Last")` or `PathToObject("Aetheryte", 2)`
    * Paths to specified object

* **`PathToEstateEntrance()`**
   * Paths to estate entrance

* **`PathToLimsaBell()`**
   * Paths to summoning bell in Limsa Lominsa

### Party Management

* **`WaitForGilIncrease(gil_increase_amount)`**
    * *Example:* `WaitForGilIncrease(1)`
    * Waits for gil increase after trade

* **`PartyInvite(party_invite_name)`**
    * *Example:* `PartyInvite("First Last")`
    * Invites player to party

* **`PartyInviteMenu(party_invite_menu_first, party_invite_menu_full)`**
    * *Example:* `PartyInviteMenu("First", "First Last")`
    * Invites via social menu

* **`PartyDisband()`**
   * Disbands the party

* **`PartyAccept()`**
   * Accepts a party invite

* **`PartyLeave()`**
   * Leaves the party

### Grand Company

* **`OpenTimers()`** 
    * Opens GC timers window

* **`MarketBoardChecker()`**
    * Waits for Market Board to open/close

* **`BuyFromStore(number_in_list, amount)`**
    * *Example:* `BuyFromStore(1, 15)` <--- buys 15 of X item
    * Buys item from in-game store

* **`CloseStore()`**
    * Closes the store window

* **`Target(target)`**
    * *Example:* `Target("Storm Quartermaster")`
    * Targets specified object/NPC

* **`DoGcRankUp()`**
    * Attempts to rank up in Grand Company

* **`CanGCRankUp()`**
    * Checks if rank up is possible

* **`OpenGcSupplyWindow(tab)`**
    * *Example:* `OpenGcSupplyWindow(1)`
    * Opens GC Supply window to specified tab

* **`CloseGcSupplyWindow()`**
    * Closes GC Supply window

* **`GcProvisioningDeliver()`**
    * Delivers items in GC Provisioning tab

### Utility and Data

* **`FindAetheryteNameByID(aetheryte_id)`**
    * *Example:* `local name = FindAetheryteNameByID("55")`
    * Finds aetheryte name by ID

* **`FindAetheryteIDByName(aetheryte_name)`**
   *Example:* `local id = FindAetheryteIDByName("Aleport")`
   * Finds aetheryte ID by name

* **`ContainsLetters(input)`**
   * *Example:* `ContainsLetters("meow")`
   * Checks if input has letters

* **`Distance(x1, y1, z1, x2, y2, z2)`**
    * *Example:* `Distance(-96.71, 18.60, 0.50, -88.33, 18.60, -10.48)` or anything that gives you an x y z pos value
    * Calculates 3D distance

* **`DistanceName(distance_char_name1, distance_char_name2)`**
    * *Example:* `DistanceName("First Last", "First Last")` or `DistanceName("Aetheryte", "Retainer Bell")`
    * Calculates distance between named objects

* **`FindWorldByID(searchID)`**
    * *Example:* `FindWorldByID(11)` or `FindWorldByID(GetHomeWorld())`
    * Finds world name by ID

* **`FindDCWorldIsOn(worldName)`**
    * *Example:* `FindDCWorldIsOn("Cerberus")` Will return Chaos
    * Finds datacenter of a world

* **`FindDutyID(duty_name)`**
    * *Example:* `FindDutyID("Sastasha")`
    * Returns ID of specified duty

* **`FindZoneID(zone)`**
    * *Example:* `FindZoneID("Limsa Lominsa Lower Decks")`
    * Returns ID of specified zone

* **`FindZoneIDByAetheryte(targetAetheryte)`**
    * *Example:* `FindZoneIDByAetheryte("Limsa Lominsa Lower Decks")`
    * Returns zone ID by Aetheryte name

* **`RelogCharacter(relog_char_name)`**
    * *Example:* `RelogCharacter("First Last@Server")`
    * Relogs to specified character

* **`EquipRecommendedGear()`**
    * Equips recommended gear

* **`WaitUntilObjectExists(object_name)`**
    * *Example:* `WaitUntilObjectExists("First Last")` or `WaitUntilObjectExists("Aetheryte")`
    * Waits for object to exist

* **`GetRandomNumber(min, max)`**
    * *Example:* `GetRandomNumber(1.5, 3.5)` or `GetRandomNumber(2, 4)`
    * Generates random number in range

* **`GetPlayerPos()`**
   * Returns player's coordinates

* **`GetPlayerJob()`**
   * Returns player's current job

* **`DoAction(action_name)`**
    * *Example:* `DoAction("Heavy Shot")`
    * Uses specified action

* **`DoGeneralAction(general_action_name)`**
    * *Example:* `DoGeneralAction("Jump")`
    * Uses specified general action

* **`DoTargetLockon(target_lockon_name)`**
    * *Example:* `DoTargetLockon()`
    * Locks on to current target

* **`IsPlayerLowerThanLevel(player_lower_level)`**
    * *Example:* `IsPlayerLowerThanLevel(100)`
    * Checks if player level is below specified

* **`IsPlayerHigherThanLevel(player_higher_level)`**
    * *Example:* `IsPlayerHigherThanLevel(1)`
    * Checks if player level is above specified

* **`AutoDutyRun(duty)`**
    * *Example:* `AutoDutyRun("Sastasha")`
    * Runs a dungeon once through AutoDuty

* **`DutyFinderQueue(duty_finder_tab_number, duty_finder_number)`**
    * *Example:* `DutyFinderQueue for "Sastasha"`
    * Queues for duty in Duty Finder

* **`DutyFinderSettings(...)`**
    * *Example:* `DutyFinderSettings(0, 1, 2, 6)` or `DutyFinderSettings(0, 1)`
    * Sets Duty Finder settings

* **`DutyFinderSettingsClear()`**
    * Clears Duty Finder settings

* **`Dismount()`**
   * Dismounts if mounted

* **`DropboxSetAll(dropbox_gil)`**
    * *Example:* `DropboxSetAll()` or `DropboxSetAll(123456)`
    * Sets Dropbox items to max, optionally sets gil

* **`DropboxClearAll()`**
    * Clears all Dropbox items

* **`IsHuntLogComplete(class, rank)`**
    * *Example:* `IsHuntLogComplete(9, 0)` or `IsHuntLogComplete(0, 1)`
    * Checks if Hunt Log rank is complete

* **`GetPlayerJobLevel(job)`**
    * *Example:* `GetPlayerJobLevel()` // `GetPlayerJobLevel("WAR")` // `GetPlayerJobLevel(11)`
    * Returns player's job level

* **`IsAetheryteAttuned(aetheryte_attuned_name)`**
    * *Example:* `IsAetheryteAttuned("Limsa Lominsa")`
   * Checks if the specified Aetheryte is attuned

* **`FindItemID(item_to_find)`**
    * *Example:* `FindItemID("Copper")`
    * Searches the item list for an item and returns it's id
