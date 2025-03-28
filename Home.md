This is an extension of Squishy6094 [character-select-coop](https://github.com/Squishy6094/character-select-coop).

Its objective is to make easy to tweak the moveset of CS characters by editing a JSON-like file. You can increase gravity, change jump strength, walk speed, even explode on death.

You can find examples in the [initial-characterstats-table.lua](https://github.com/GustavoSasaki/character-stats/blob/main/initial-characterstats-table.lua).

![glide_dive__opt](https://github.com/user-attachments/assets/9f76310d-03ed-4972-b2f5-ec494a4b01bc)
![jumpinifity_opt](https://github.com/user-attachments/assets/1e425bc3-fe6a-4cf2-ae86-78baef218472)
![super_side_flip_opt](https://github.com/user-attachments/assets/d2ab21ea-f44d-4ded-9a1e-a2868a1f88ef)


## How to Install
- Download the character-select-coop ZIP file from [releases](https://github.com/Squishy6094/character-select-coop/releases) and unzip into mod folder
- Download the easy-custom-movesets ZIP file from [releases](https://github.com/GustavoSasaki/character-stats/releases) and unzip into mod folder
- Optional (enable the use of saultube animation stats): Download the ZIP file from [Credits Jumping Animation](https://mods.sm64coopdx.com/threads/credits-jumping-animation.1959/#post-7532) and unzip into mod folder
- Enable character-select-coop and easy-custom-movesets in sm64coopDX mod screen.

## Adding/Editing movesets
Go to [initial-characterstats-table.lua](https://github.com/GustavoSasaki/character-stats/blob/main/initial-characterstats-table.lua) file and add an new item with the name of your character and the stats you want.

For example, to add the move drop dash to Burger Man, add this to the file. 
```
{
    name = 'Burger Man',
    drop_dash_on = true,
}
```

 [Here](https://github.com/GustavoSasaki/Easy-Custom-Movesets/commit/5092ebb5fc7240add49b0823b41b9da56a45a8f8#diff-0b5af3a80278f43c00a5c257a6f479581e4e82e3c5ab5a31a4bc34415554a1b5R453) is an commit witch I added turkey wario.

## Integrating your mod

Inside your main.lua, after _G.charSelect.character_add , to change the character stats you have to execute _G.customMoves.character_add.

```
-- Default Character Select Code
_G.charSelect.character_add(
    "Custom Model",
    {"Custom Model Description", "Custom Model Description"},
    "Custom Model Creator",
    {r = 255, g = 200, b = 200},
    E_MODEL_CUSTOM_MODEL,
    CT_MARIO,
    get_texture_info("custom-icon")
)

-- Modify character stats if customMoves exists
if _G.customMovesExists then
    _G.customMoves.character_add({
        name = "Custom Model",
        swimming_speed = 500
    })
end
```

For example, to add support to the Iono character mod, I added line 61-63 to the Iono main.lua [Here](https://drive.google.com/file/d/1iDUI6F45hVG3WOxtA0v9cLMkHl9laUra/view) .