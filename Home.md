# Aliases
To change aliases for the commands (that is, using `.079 cops` instead of `.079 mtf`, head over to the `pro079.txt` file inside your sm_translations folder and change it from there. That way, sharing translations is easier.

Also, don't forget to change the "Usage" translations too! Check the whole translation file!

# Translations

A guide for translations can be found [BY CLICKING HERE](https://github.com/RogerFK/pro079/wiki/Translations)

# Configs
## Global configs

| Config Option | Value Type | Default Value | Description |
|:-------------:|:----------:|:-------------:|:----------------------------------------------------------------------------------------------------------------------:|
| p079_enable | boolean | true | Enables/disables this plugin. Might be useful for other plugins |
| p079_tesla | boolean | true | Enables/disables the tesla-disabling feature |
| p079_info | boolean | true | Enables/disables the info command |
| p079_ult | boolean | true | Enables/disables ultimates |
| p079_suicide | boolean | true | Enables/disables a way for SCP-079 to suicide. You might want to disable this feature if you use lone-079 |
| p079_mtf | boolean | true | Enables/disables the MTF command (the one to fake the MTF coming) |
| p079_chaos | boolean | false | Enables/disables the chaos command |
| p079_scp | boolean | true | Enables/disables the SCP fake death messages |
| p079_gen | boolean | true | Enables/disables the fake generator messages |
| p079_tips | boolean | true | Displays tips about how to use SCP-079 and this plugin. Can be changed so it is a custom message through translations. |
| p079_cassie_cooldown | float | 30.0 | The default cooldown for commands that use CASSIE (if it's below 4, it will never announce it to the SCP-079s) |
| p079_broadcast_enable | boolean | true | Enables the broadcast telling the PC there's this plugin at the start of the round |

***

## Specific configs
 - [Teslas command configs](https://github.com/RogerFK/pro079/wiki/Tesla-commands)
 - [MTF/Chaos command configs](https://github.com/RogerFK/pro079/wiki/MTF-Chaos-command)
 - [SCP command configs](https://github.com/RogerFK/pro079/wiki/SCP-command)
 - [Generator command configs](https://github.com/RogerFK/pro079/wiki/Generators-command)

# More info
 - Ultimates, for now, are completely hardcoded and can't be modified. At all. Not through configs, at least. If I see enough interest in this feature, by both devs and normal users, I'll make an API for it
 - The info command will not get completely deleted, but will get modified as it seems that a good translation can change TRANSLATION_ERROR to show what it should show. Yeah, the TRANSLATION_ERROR isn't intended. It's devs being lazy, tiny brains, both or something like that.