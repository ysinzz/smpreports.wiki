API utilizes a Powerful Action System. This allows you to trigger multiple events (messages, sounds, commands, etc.)<br>
Actions follow a standard syntax: "action-type: variables"

# Available Action Types
| Action | Description | Usage Example |
| :--- | :--- | :--- |
| **message** | Sends a message to the player. | `message: &aHello!` |
| **console-message** | Logs a message to the server console. | `console-message: Player triggered action` |
| **set-health** | Sets the sender's health (Double). | `set-health: 20.0` |
| **kill** | Kills the sender. | `kill` |
| **kill-player** | Kills a specific player by name. | `kill-player: <Nickname>` |
| **actionbar-message** | Displays text in the action bar. | `actionbar-message: &cWarning!` |
| **teleport** | Teleports sender to coordinates. | `teleport: <X> <Y> <Z>` |
| **teleport-player** | Teleports a player to a specific world/coord. | `teleport-player: <Player> <World> <X> <Y> <Z>` |
| **heal** | Restores sender to full health. | `heal` |
| **heal-player** | Heals a specific player. | `heal-player: <Nickname>` |
| **sound** | Plays a sound (lowercase, dot format). | `sound: entity.villager.no` |
| **sound-advanced** | Plays sound with specific parameters. | `sound-advanced: <Volume> <Pitch> <SoundID>` |
| **command** | Executes a command as the player. | `command: spawn` |
| **console-command** | Executes a command via console. | `console-command: ban {to}` |
| **particle** | Spawns particles. | `particle: <ID> <Count>` |
| **gamemode** | Changes sender's gamemode. | `gamemode: SPECTATOR` |
| **effect** | Applies a potion effect. | `effect: <ID> <Duration> <Level>` |

## Examples
```yaml
# 1
reloaded:
  - 'message: &aReloaded!'

# 2
invalid-player:
  - 'message: '
  - 'message: &c&l ❌ | &r&7You can''t report offline player!'
  - 'message: '
  - 'actionbar-message: &c&lFAILED'
  - 'sound: entity.villager.no'
```