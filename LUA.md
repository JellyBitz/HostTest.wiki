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
  - type_id (`int`) ─ ? (Always 1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register
<blockquote>

Example
```py
LuaInsertQuest(1,"quest.sct","QNO_SD_RE_001")
```

</blockquote>

### LuaInsertEvent
Registers a function to be used as an event
```jade
LuaInsertEvent(type_id,file_name,func_name)
```
- PARAMETERS : 
  - type_id (`int`) ─ ? (Always 1)
  - file_name (`string`) ─ Filename where is allocated the function to register
  - func_name (`string`) ─ Function name to register
<blockquote>

Example
```py
LuaInsertEvent(1,"event.sct","QEV_LEVEL_CH_POTION")
```

</blockquote>

### LuaInsertNpc
Links the NPC to execute the current function process
```jade
LuaInsertEvent(count,codenames)
```
- PARAMETERS : 
  - count (`int`) ─ Number of NPC to be linked
  - codenames (`*args` as `string`) ─ Codenames from NPC
<blockquote>

Example
```py
LuaInsertNpc(3,"NPC_CH_EVENT_KISAENG1","NPC_CH_EVENT_KISAENG2","NPC_CH_EVENT_KISAENG3")
```

</blockquote>





