## This ONLY covers the modules distributed inside the `Modules.zip` in the releases page.
# Tesla
| Config Option | Value Type | Default Value | Description |
|:----------------------:|:----------:|:-------------:|:----------------------------------------------------------------------------------------------------------------------:|
| p079_tesla_enable | bool | true | Enables/disables this feature completely |
| p079_tesla_cost | int | 40 | Cost for the "tesla" command, that disables the tesla of the room you're in |
| p079_tesla_level | int | 1 | Minimum level for the tesla and teslas command |
| p079_tesla_remaining | int | 5 | Remaining seconds to start the countdown for SCP-079 about when the teslas will be re-enabled |

# MTF
| Config Option | Value Type | Default Value | Description |
|:-----------------:|:----------:|:-------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------:|
| p079_mtf_enable | bool | true | Enables/disables this feature completely |
| p079_mtf_cooldown | int | 60 | Cooldown for the MTF command (in seconds) |
| p079_mtf_level | int | 2 | Minimum level required for the MTF command |
| p079_mtf_cost | int | 70 | Cost for the MTF command |
| p079_mtf_maxscp | int | 5 | Maximum amount of SCPs the user can say are left. Done in order to avoid people from doing 29301934124 SCPs and syncing them with the generator command. |

# Chaos
| Config Option | Value Type | Default Value | Description |
|:-------------------:|:----------:|:-------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------:|
| p079_chaos_enable | bool | true | Enables/disables this feature completely |
| p079_chaos_cooldown | int | 50 | Cooldown for the Chaos command |
| p079_chaos_level | int | 2 | Minimum level required for the Chaos command |
| p079_chaos_cost | int | 50 | Cost for the Chaos command |
| p079_chaos_msg | string | `warning . chaosinsurgency detected in the surface` | Message that will play. *(Protip: you can change the alias and place a meme here)* |

# SCP
| Config Option | Value Type | Default Value | Description |
|:-----------------:|:-----------:|:-----------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| p079_scp_enable | bool | true | Enables/disables this feature completely |
| p079_scp_cooldown | int | 30 | Cooldown for the SCP command |
| p079_scp_level | int | 2 | Minimum level required for the SCP command |
| p079_scp_cost | int | 40 | Cost for the SCP command |
| p079_scp_list | string list | `173, 096, 106, 049, 939` | The list of SCPs the player can fake deaths for. Copy the default ones and add new ones like 682 or 343 if you really want to, but please don't tell me it's a bug if you try to add new ones and you can't fake the old ones. |

Example for `p079_scp_list`:
```yaml
# If you have SCP-966, for example:
p079_scp_list: 173, 096, 106, 049, 939, 966
```
# Generator (gen)
| Config Option | Value Type | Default Value | Description |
|:-----------------:|:----------:|:-------------:|:----------------------------------------------------------------------------------------------------------------------:|
| p079_gen_enable | bool | true | Enables/disables this feature completely |
| p079_gen_cooldown | int | 60 | Cooldown for the Generator command (seconds) |
| p079_gen_cost | int | 40 | Cost for the Generator command |
| p079_gen_level | int | 2 | Minimum level to use the generator command |
| p079_gen_cost_blackout | int | 40 | Additional cost for the Generator 5 and 6 command (sums over the normal cost) |
| p079_gen_penalty | int | 60 | For how long there will be a time penalty (in seconds) after using gen 5 or gen 6 |
| p079_gen_level_blackout | int | 3 | Sets the minimum level for the generator 5 and 6 command, as it causes a blackout |