[LUA](https://www.lua.org/about.html) is used as an extension scripting language to handle the interactions between NPC and player.

|  SRO  | LUA |
|-------|-----|
| v188  | 5.1 |
| v230+ | 5.3 |

### Compiler
- https://luabinaries.sourceforge.net/

### Decompiler
- https://luadec.metaworm.site/
- https://github.com/viruscamp/luadec
- https://github.com/HansWessels/unluac

## API Functions

### LuaInsertQuest
Registers a function to be used for quests
```jade
LuaInsertQuest(type_id,file_name,func_name)
```
- PARAMETERS : 
  - type_id (`int`) ─ ? (1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register

<sub>Example</sub>
```lua
LuaInsertQuest(1,"quest.sct","QNO_SD_RE_001")
```

---

### LuaInsertEvent
Registers a function to be used as an event
```jade
LuaInsertEvent(type_id,file_name,func_name)
```
- PARAMETERS : 
  - type_id (`int`) ─ ? (1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register

<sub>Example</sub>
```lua
LuaInsertEvent(1,"event.sct","QEV_LEVEL_CH_POTION")
```

---

### LuaInsertNpc
Links the NPC to execute the current function process
```jade
LuaInsertNpc(count,codenames)
```
- PARAMETERS : 
  - count (`int`) ─ Number of NPC to be linked
  - codenames (`*args` as `string`) ─ Codenames from NPC

<sub>Example</sub>
```lua
LuaInsertNpc(3,"NPC_CH_EVENT_KISAENG1","NPC_CH_EVENT_KISAENG2","NPC_CH_EVENT_KISAENG3")
```

---

### LuaInsertDropItem
Registers an item drop globally for all monsters
```jade
LuaInsertDropItem(count,codenames,chances)
```
- PARAMETERS : 
  - count (`int`) ─ Number of items to be set
  - codenames (`*args` as `string`) ─ Codename from item
  - chances (`*args` as `int` in [0, 100]) ─ Chance of drop the item in percent

<sub>Example</sub>
```lua
LuaInsertDropItem(2,"ITEM_ETC_MOON_GEM",100,"ITEM_ETC_MOON_POT",100)
```

---

### SetEventOne
Set text from the first trigger action on event
```jade
SetEventOne(event_id,codename,unk1,unk2,unk3)
```
- PARAMETERS : 
  - event_id (`int`) ─ Unique identifier for the event
  - codename (`string`) ─ Codename from text reference
  - unk1 (`int`) ─ ? (1)
  - unk2 (`int`) ─ ? (1)
  - unk3 (`int`) ─ ? (0, 1)

<sub>Example</sub>
```lua
EventID = 40008
SetEventOne(EventID,"SN_QEV_LEVEL_CH_POTION",1,1,0)
```

---

### SetEventTwo
Set texts from all possible trigger actions on event
```jade
SetEventTwo(count,codenames)
```
- PARAMETERS : 
  - count (`int`) ─ Number of codenames to be set
  - codenames (`*args` as `string`) ─ Codenames from the text references

<sub>Example</sub>
```lua
SetEventTwo(2,"SN_TALK_QEV_LEVEL_CH_POTION_B","SN_TALK_COMMON_EXIT")
```

---

### InsertPayItemCodeName
Registers the items that gonna be rewarded or exchanged in the process
```jade
InsertPayItemCodeName(count,codenames)
```
- PARAMETERS : 
  - count (`int` in [0, 120]) ─ Number of codenames to be set
  - codenames (`*args` as `string`) ─ Codenames from items

<sub>Example</sub>
```lua
InsertPayItemCodeName(3,
  "ITEM_ETC_E051123_AGILITY_SCROLL",
  "ITEM_ETC_E051123_EVATION_SCROLL",
  "ITEM_ETC_E051123_HIT_SCROLL"
)
```

---

### InsertPayItemRatio
Registers the reward ratio for the items registered with [InsertPayItemCodeName](#InsertPayItemCodeName)
```jade
InsertPayItemRatio(count,ratios)
```
- PARAMETERS : 
  - count (`int`) ─ Number of ratios to be set
  - ratios (`*args` as `float`) ─ Percent values, the sum should give 100

<sub>Example</sub>
```lua
InsertPayItemRatio(3,32.5,32.5,35)
```

---

### InsertMenuStringList
Links NPC dialog texts to the results from action events at the current function process
```jade
InsertMenuStringList(npc_codename,event_count,event_codename,dialog_codename)
```
- PARAMETERS : 
  - npc_codename (`int`) ─ Codename from NPC to link
  - event_count (`int`) ─ Number of event results to be set
  - event_codename (`*args` as `string`) ─ Codename from event result
  - text_codename (`*args` as `string`) ─ Codename from text reference to show

<sub>Example</sub>
```lua
InsertMenuStringList("NPC_CH_EVENT_KISAENG1", 5,
  "EVENT_MENUSTRING_GREETING","SN_NPC_CH_EVENT_KISAENG1_QS",
  "EVENT_MENUSTRING_REQUEST_ACCEPT_QUEST","SN_TALK_QEV_CH_EVENT_KISAENG_GLOBAL2011_2_A",
  "EVENT_MENUSTRING_NOT_ACHIEVED","SN_TALK_QEV_CH_EVENT_KISAENG_GLOBAL2011_2_E",
  "EVENT_MENUSTRING_INVENTORY_FULL","SN_TALK_QEV_CH_EVENT_KISAENG_GLOBAL2011_2_D",
  "EVENT_MENUSTRING_ACHIEVED","SN_TALK_QEV_CH_EVENT_KISAENG_GLOBAL2011_2_C"
)
```

---

### LuaInsertFunctionStringList
Register the callback function which handles the talking process from event
```jade
LuaInsertFunctionStringList(unk1,unk2,callback_name)
```
- PARAMETERS : 
  - unk1 (`int`) ─ ? (1)
  - unk2 (`string`) ─ ? ("CONVERSATION_SINGLE")
  - callback_name (`string`) ─ Name of the callback function from first action

<sub>Example</sub>
```lua
CONVERSATION_SINGLE = 0
LuaInsertFunctionStringList(1,"CONVERSATION_SINGLE","KISAENG_LETTER_THANKS_Conversation")
-- ...
function KISAENG_LETTER_THANKS_Conversation(conversation_state,npc_codename)
  --- code here
end
```