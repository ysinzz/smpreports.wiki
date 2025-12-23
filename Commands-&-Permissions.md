| Command | Description | Permission (Default) |
| :--- | :--- | :--- |
| `/report <Nickname>` | Send a report about a player for staff review. | `smpreports.report` |
| `/reports` | View a GUI/List of all current active reports. | `smpreports.reports` |
| `/reports help` | View a help menu for both players and admins. | `smpreports.adminhelp` |
| `/rs take <ID>` | Claim a specific report to begin an investigation. | `smpreports.rs` |
| `/rs finish <status>` | Close a report with a status (success, failed, or ignored). | `smpreports.rs` |
| `/rs untook` | Release a report you currently have claimed. | `smpreports.rs` |
| `/rs delete` | Permanently delete the report you have currently taken. | `smpreports.rs` |
| `/rs info` | View detailed metadata about your currently taken report. | `smpreports.rs` |
| `/rs <teleport_type>` | Teleport to the reporter (**from**) or target (**to**) at their current (**now**) or original (**early**) location. | `smpreports.rs` |
| `/reports reload` | Reload the plugin configuration and action settings. | `smpreports.reload` |

## Teleportation Additional
The /rs tp_ commands are highly specific to help you catch rule-breakers in the act:<br>
`tp_to_now`: Teleport to the suspect's current location.<br>
`tp_to_early`: Teleport to where the suspect was when the report was first filed.<br>
`tp_from_now`: Teleport to the reporter's current location.<br>

# Other Permissions
| Permission (Default) | Description |
| :--- | :--- |
| `smpreports.notification` | Allows a user to receive real-time alerts whenever a new report is filed by a player. |
| `smpreports.adminjoinnotify` | Sends a summary of all currently pending reports to the staff member as soon as they log into the server. |