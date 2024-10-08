[LUA](https://www.lua.org/about.html) is used as an extension scripting language to handle the interactions between NPC and player.

|  SRO  | LUA |
|-------|-----|
| v188  | 5.1 |
| v230+ | 5.3 |

### Compilers
- https://luabinaries.sourceforge.net/

### Decompilers
- https://luadec.metaworm.site/
- https://github.com/viruscamp/luadec
- https://github.com/HansWessels/unluac

## API Functions

### LuaInsertQuest
Registers a function to be used for quests

- PARAMETERS : 
  - type_id (`int`) ─ ? (Always 1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register
```py
LuaInsertQuest(1,"quest.sct","QNO_SD_RE_001")
```

### LuaInsertEvent
Registers a function to be used as an event
- PARAMETERS : 
  - type_id (`int`) ─ ? (Always 1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register
```py
LuaInsertEvent(1,"event.sct","QEV_LEVEL_CH_POTION")
```

### LuaInsertNpc
Links the NPC to execute the current function process
- PARAMETERS : 
  - count (`int`) ─ Number of NPC to be linked
  - codenames (`*args` as `string`) ─ Codenames from NPC

```py
LuaInsertNpc(3,"NPC_CH_EVENT_KISAENG1","NPC_CH_EVENT_KISAENG2","NPC_CH_EVENT_KISAENG3")
```




