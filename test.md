## Lua Functions Summary

### File and Data Handling

| Function | Description | Usage |
|---|---|---|
| `LoadFileCheck()` | Logs a success message upon loading the VAC functions file. | `LoadFileCheck()` |
| `EnsureFolderExists(folder_path)` | Checks if a folder exists at the given path; creates it if it doesn't. | `EnsureFolderExists("\\path\\to\\your\\folder")` |
| `dofile(filename)` | Loads and executes a Lua file. | `local vac_lists = dofile(os.getenv("appdata") .. "\\XIVLauncher\\pluginConfigs\\SomethingNeedDoing\\vac_lists.lua")` |

### Character Actions and Checks

| Function | Description | Usage |
|---|---|---|
| `InteractAndWait()` | Interacts with the current target and waits until the player is available. | `InteractAndWait()` |
| `LoginCheck()` | Waits until the player's nameplate is visible and the player is ready. | `LoginCheck()` |
| `VNavChecker()` | Waits until the player's navigation path is no longer running (likely to be removed in the future). | `VNavChecker()` |
| `Interact()` | Interacts with the current target. | `Interact()` |
| `AttuneAetheryte()` | Attunes with the Aetheryte, exits menus if already attuned. | `AttuneAetheryte()` |
| `IsInParty()` | Checks if the player is in a party. | `if IsInParty() then ... end` |
| `ZoneCheck(zone_name)` | Checks if the player is in the specified zone. | `if ZoneCheck("Limsa Lominsa Lower Decks") then ... end` |
| `Echo(text)` | Prints the provided text to the chat. | `Echo("Hello, world!")` |
| `Sleep(time)` | Pauses the script for the specified time in seconds. | `Sleep(0.5)` or `Sleep("2.0")` |
| `ZoneTransitions()` | Waits for a zone transition to complete and the player to be available. | `ZoneTransitions()` |
| `QuestNPC(DialogueType, DialogueConfirm, DialogueOption)` | Handles NPC interactions, supports one dialogue option. | `QuestNPC("SelectYesno", true, 0)` |
| `QuestNPCSingle(dialogue_type, dialogue_confirm, dialogue_option)` | Handles NPC interactions, `dialogue_option` is optional | `QuestNPCSingle("SelectYesno", true, 0)` |
| `FindNearestObject(object_name)` | Returns coordinates of the nearest object with the given name | `local x, y, z = FindNearestObject("Goblin")` |
| `TargetNearestEnemy(target_name, radius)` | Targets the nearest enemy within the radius | `TargetNearestEnemy("Skeleton", 20)` |
| `FindDistanceToObject(object_name)` | Returns the distance from the player to an object | `local distance = FindDistanceToObject("Chest")` |
| `FindDistanceToPos(pos_x, pos_y, pos_z)` | Returns the distance from the player to specified coordinates | `local distance = FindDistanceToPos(100, 50, -20)` |
| `FindAndKillTarget(target_name, target_radius)` | Finds and attacks the specified target within the radius | `FindAndKillTarget("Bandit", 30)` |
| `GetNodeTextLookupUpdate(get_node_text_type, get_node_text_location, get_node_text_location_1, get_node_text_location_2)` | Used by `QuestChecker` and `NodeScanner` to get node text | `GetNodeTextLookupUpdate("_ToDolist", 16, 3, 4)` |
| `QuestChecker(target_name, target_distance, get_node_text_type, get_node_text_match)` | Finds the target in `_ToDolist` node and kills them until the quest is complete | `QuestChecker("Goblin", 50, "_ToDoList", "Slay 3 goblins.")` |
| `NodeScanner(get_node_text_type, get_node_text_match)` | Scans a node for specific text and returns its location | `NodeScanner("_ToDoList", "Slay 3 goblins.")` |
| `extractTask(text)` | Extracts the task description from a node text string by removing progress numbers. | `local task = extractTask("Deliver 3/3 apples.")` -> `"Deliver apples."` |
| `OpenHuntLog(class, rank, show)` | Opens the Hunting Log to the specified class, rank, and display filter. | `OpenHuntLog(9, 0, 2)` (Opens Grand Company log, rank 0, showing incomplete entries) |
| `CloseHuntLog()` | Closes the Hunting Log if it's open. | `CloseHuntLog()` |
| `HuntLogCheck(target_name, class, rank)` | Checks if a specific target is completed in the Hunting Log. | `HuntLogCheck("Amalj'aa Hunter", 9, 0)` |
| `CheckTargetAmountNeeded(sub_node)` | Helper function for `HuntLogCheck` to determine the remaining target amount. | Internal use within `HuntLogCheck`. |
| `FindTargetNode()` | Helper function for `HuntLogCheck` to find the node containing the target information. | Internal use within `HuntLogCheck`. |
| `DoHuntLog(target_name, target_distance, class, rank)` | Automates hunting and killing targets from the Hunting Log until completion. | `DoHuntLog("Amalj'aa Hunter", 40, 9, 0)` |
| `Teleporter(location, tp_kind)` | Teleports the player to the specified location using the specified method ("tp" for Teleport, "li" for Lifestream). | `Teleporter("Limsa Lominsa", "tp")` or `Teleporter("Gridania", "li")` |
| `UseItemTeleport(location)` | Uses a teleport item to teleport to the specified location. | `UseItemTeleport("Maelstrom")` |
| `Mount(mount_name)` | Attempts to mount the specified mount or a company chocobo if no name is provided. | `Mount("SDS Fenrir")` or `Mount()` |
| `LogOut()` | Logs the player out of the game. | `LogOut()` |
| `Movement(x_position, y_position, z_position, range)` | Moves the player to the specified coordinates, optionally stopping within a certain range. | `Movement(100, 50, -20, 5)` (Moves to coordinates and stops within 5 units) |
| `GetSquaredDistanceToTarget(xpos, ypos, zpos)` | Helper function for `Movement` to calculate the squared distance to the target. | Internal use within `Movement`. |
| `IsWithinRange(xpos, ypos, zpos)` | Helper function for `Movement` to check if the current position is within the target range. | Internal use within `Movement`. |
| `NavToDestination()` | Helper function for `Movement` to initiate movement towards the destination using vnavmesh. | Internal use within `Movement`. |
| `CheckIfStuck()` | Helper function for `DoQuest` to handle stuck checks during questing. | Internal use within `DoQuest`. |

### Grand Company Functions

| Function | Description | Usage |
|---|---|---|
| `OpenTimers()` | Opens the Grand Company timers window. | `OpenTimers()` |
| `MarketBoardChecker()` | Waits for the market board to close if it's open. | `MarketBoardChecker()` |
| `BuyFromStore(number_in_list, amount)` | Buys a specified quantity of an item from the store. | `BuyFromStore(1, 10)` (Buys 10 of the first item in the store list) |
| `BuyFromStoreSingle(number_in_list)` | Buys a single item from the store. | `BuyFromStoreSingle(3)` (Buys 1 of the third item in the store list) |
| `CloseStore()` | Closes the store window. | `CloseStore()` |
| `Target(target)` | Targets the specified target. | `Target("Merchant")` |
| `DoGcRankUp()` | Attempts to rank up the player's Grand Company rank if eligible. | `DoGcRankUp()` |
| `CanGCRankUp()` | Checks if the player meets the requirements to rank up in their Grand Company. | `local can_rank_up, next_rank = CanGCRankUp()` |
| `OpenGcSupplyWindow(tab)` | Opens the Grand Company supply window to a specific tab (0: Supply, 1: Provisioning, 2: Expert Delivery). | `OpenGcSupplyWindow(1)` |
| `CloseGcSupplyWindow()` | Closes the Grand Company supply window. | `CloseGcSupplyWindow()` |
| `GcProvisioningDeliver()` | Delivers all available items in the Provisioning tab
| `FindWorldByID(searchID)` | Finds a world name by its ID. | `local world_name = FindWorldByID(1)` |
| `FindDCWorldIsOn(worldName)` | Finds the data center a world is on. | `local datacenter = FindDCWorldIsOn("Cerberus")` |
| `FindDutyID(duty_name)` | Finds the duty ID associated with a given duty name. | `local duty_id = FindDutyID("The Bowl of Embers (Hard)")` |
| `FindZoneID(zone)` | Returns the ID of the zone you search for. | `FindZoneID("Limsa Lominsa Lower Decks")` |
| `FindZoneIDByAetheryte(targetAetheryte)` | Returns the ID of the zone of the aetheryte you search for. | `FindZoneIDByAetheryte("Limsa Lominsa Lower Decks")` |
| `FindAetheryteNameByID(aetheryte_id)` | Finds the name of an aetheryte by its ID. | `local name = FindAetheryteNameByID("55")` |
| `FindAetheryteIDByName(aetheryte_name)` | Finds the ID of an aetheryte by its name. | `local id = FindAetheryteIDByName("Aleport")` |
| `ContainsLetters(input)` | Checks if the input string contains any letters. | `if ContainsLetters("123abc456") then ... end` |

### Utility Functions

| Function | Description | Usage |
|---|---|---|
| `Distance(x1, y1, z1, x2, y2, z2)` | Calculates the distance between two sets of 3D coordinates. | `local distance = Distance(0, 0, 0, 10, 10, 10)` |
| `DistanceName(distance_char_name1, distance_char_name2)` | Calculates the distance between two objects by their names. | `local distance = DistanceName("Player", "NPC")` |
| `PathToObject(path_object_name, range)` | Finds the specified object and moves the player towards it, optionally stopping at a specified range. | `PathToObject("Treasure Chest")` or `PathToObject("NPC", 5)` |
| `PathToEstateEntrance()` | Moves the player to the entrance of their estate. | `PathToEstateEntrance()` |
| `PathToLimsaBell()` | Moves the player to the summoning bell in Limsa Lominsa Lower Decks. | `PathToLimsaBell()` |
| `WaitForGilIncrease(gil_increase_amount)` | Waits until the player's gil increases by the specified amount. | `WaitForGilIncrease(1000)` |
| `WaitForGilDecrease(gil_decrease_amount)` | Waits until the player's gil decreases by the specified amount. | `WaitForGilDecrease(500)` |
| `PartyInvite(party_invite_name)` | Invites the specified player to the party. | `PartyInvite("John Doe")` |
| `PartyInviteMenu(party_invite_menu_first, party_invite_menu_full)` | Invites a player to the party through the social menu. | `PartyInviteMenu("John", "John Doe")` |
| `PartyDisband()` | Disbands the current party if the player is the party leader. | `PartyDisband()` |
| `PartyAccept()` | Accepts a pending party invitation. | `PartyAccept()` |
| `PartyLeave()` | Leaves the current party. | `PartyLeave()` |
| `EstateTeleport(estate_char_name, estate_type)` | Teleports the player to a friend's estate. | `EstateTeleport("Jane Smith", 1)` (Teleports to Jane Smith's personal estate) |
| `RelogCharacter(relog_char_name)` | Relogs the specified character (requires AutoRetainer plugin). | `RelogCharacter("John Doe@Diabolos")` |
| `EquipRecommendedGear()` | Equips the recommended gear for the player's current class/job. | `EquipRecommendedGear()` |
| `WaitUntilObjectExists(object_name)` | Waits until the specified object exists near the player. | `WaitUntilObjectExists("Quest NPC")` |
| `GetRandomNumber(min, max)` | Generates a random number between the specified minimum and maximum values. | `local random_wait_time = GetRandomNumber(1.0, 2.5)` |
| `GetPlayerPos()` | Returns the player's current position as a formatted string (x, y, z). | `local player_pos = GetPlayerPos()` |
| `GetPlayerJob(player_job_full_name)` | Returns the player's current job abbreviation or full name if `player_job_full_name` is true. | `local job_abbr = GetPlayerJob()` or `local job_full_name = GetPlayerJob(true)` |
| `DoAction(action_name)` | Executes the specified action. | `DoAction("Heavy Shot")` |
| `DoGeneralAction(general_action_name)` | Executes the specified general action. | `DoGeneralAction("Jump")` |
| `DoTargetLockon(target_lockon_name)` | Locks on to the current target. | `DoTargetLockon()` |
| `IsQuestDone(quest_done_name)` | Checks if the specified quest is completed. | `if IsQuestDone("Into the Aery") then ... end` |
| `DoQuest(quest_do_name)` | Starts the specified quest if it's not already completed. | `DoQuest("It's Probably Pirates")` or `DoQuest(65538)` |
| `IsPlayerLowerThanLevel(player_lower_level)` | Checks if the player's level is lower than the specified level. | `if IsPlayerLowerThanLevel(50) then ... end` |
| `IsPlayerHigherThanLevel(player_higher_level)` | Checks if the player's level is higher than the specified level. | `if IsPlayerHigherThanLevel(70) then ... end` |
| `AutoDutyRun(duty)` | Runs a dungeon once through AutoDuty. | `AutoDutyRun("Sastasha")` |
| `DutyFinderQueue(duty_finder_tab_number, duty_finder_number)` | Queues for a specific duty in the Duty Finder and waits until the duty is completed. | `DutyFinderQueue(0, 1)` (Queues for the first duty in the first tab) |
| `DutyFinderSettings(...)` | Sets various Duty Finder settings based on provided options. | `DutyFinderSettings(0, 1, 2)` (Enables "Join Party in Progress," "Unrestricted Party," and "Level Sync") |
| `DutyFinderSettingsClear()` | Clears all Duty Finder settings. | `DutyFinderSettingsClear()` |
| `ReturnHomeWorld()` | Teleports the player back to their home world if they are not already there. | `ReturnHomeWorld()` |
| `CheckPluginsEnabled(...)` | Checks if the specified plugins are enabled and echoes the results. | `CheckPluginsEnabled("AutoRetainer", "TeleporterPlugin")` |
| `FindItemID(item_to_find)` | Searches for an item by name and returns its ID. | `local copper_ingot_id = FindItemID("Copper Ingot")` |
| `IsAetheryteAttuned(aetheryte_attuned_name)` | Checks if the specified Aetheryte is attuned. | `if IsAetheryteAttuned("Limsa Lominsa") then ... end` |
| `GetLocalTime()` | Returns the local time in HH:MM:SS format. | `local current_time = GetLocalTime()` |
| `GetServerTime()` | Returns the server time (UTC) in HH:MM:SS format. | `local server_time = GetServerTime()` |
| `GetEorzeanTime()` | Returns the in-game Eorzean time in HH:MM:SS format. | `local eorzean_time = GetEorzeanTime()` |
| `ReturnTeleport()` | Uses the /return command to teleport the player back to their home Aetheryte. | `ReturnTeleport()` |
| `IsTeleportUnlocked()` | Checks if the player has unlocked the ability to teleport. | `if IsTeleportUnlocked() then ... end` |
| `AttuneAethernetShard()` | Interacts with an Aethernet Shard to attune to it. | `AttuneAethernetShard()` |
| `GetCharacterLevel()` | Returns the player's current level. | `local level = GetCharacterLevel()` |
| `ExitGame()` | Exits the game. | `ExitGame()` |

### Submersible Functions

| Function | Description | Usage |
|---|---|---|
| `GetSubmersibleParts()` | Returns the currently equipped submersible parts in abbreviation form (e.g., "SSSS"). | `local parts = GetSubmersibleParts()` |
| `GetSubmersibleRank(sub_number)` | Returns the rank of the specified submersible (or the first one if not specified). | `local rank = GetSubmersibleRank(1)` |
| `GetSubmersibleName(sub_number)` | Returns the name of the specified submersible (or the first one if not specified). | `local name = GetSubmersibleName(1)` |
| `GetSubmersibleExperience()` | Returns the experience of the currently open submersible. | `local exp = GetSubmersibleExperience()` |
| `SelectSubmersible(sub_number)` | Selects the specified submersible in the "SelectString" menu. | `SelectSubmersible(3)` |
| `ChangeSubmersibleParts(desired_parts)` | Changes the submersible parts to the specified configuration. | `ChangeSubmersibleParts("AABB")` |