# Quill of Origin documentation

Anyone with a power of the scribe power type described below will see messages logged into `quilloforigin:chat_book` items they possess as long as the conditions are fulfilled.

Chat books don't fill past 100 pages, can be put and read on lecterns as well as from hands (like signed books can), and can be copied by crafting them with book and quill (just like signed books). Big messages that take more than one page by themselves - which are only possible to send through command blocks or functions - get truncated.

If the `copiesStayChatBooks` gamerule, which is false by default, is true, copies of chat books will also be chat books and continue logging messages, otherwise they'll be signed books.

## Data-driven fields

### `quilloforigin:scribe` power type

Field | Type | Default value | Description
------|------|----------------|--------------
`mainhand` | Boolean | true | Whether to log into books held in the main hand
`offhand` | Boolean | true | Whether to log into books held in the off-hand
`hotbar` | Boolean | false | Whether to log into books in the rest of the hotbar
`inventory` | Boolean | false | Whether to log into books held in the rest of the inventory (armor excluded)
`entity_action` | Entity action | *Optional* | Triggers on the player if a message has been logged into at least one chat book [1.1.0+]
`item_action` | Item action | *Optional* | Triggers on each chat book stack into which a message has been logged [1.1.0+]
`message_condition` | Message condition | *Optional* | If set, the message will only be logged if it fits the condition
`condition` | Entity condition | *Optional* | The usual power condition

### Message conditions
- `constant`/`and`/`or` (with `quilloforigin` namespace, not `origins`)
- `sent_by_entity`: whether the message was sent by an entity (setting an `entity_condition` inside will also check that it's a living entity that verifies the entity condition) according to the game (not necessarily true for everything you'd think it's true for)
- `sent_by_server`: whether the message wasn't sent by an entity
- `message_event`: the event the message corresponds to (fields: `message_event` (single) or `message_events` (array)):
- - `regular` (normal chat message)
- - `me` (/me command)
- - `tell_incoming` (received /tell)
- - `tell_outgoing` (sent /tell)
- - `tm` (/teammsg, /tm command)
- - `tellraw` (/tellraw command)
- - `say` (/say command)
- - `connect` (player connection message, isn't logged for the player that connects)
- - `disconnect` (player disconnection message, is logged for the player that disconnects)
- - `advancement` (advancement message)
- - `public_death` (a death visible to all players (does not concern team deaths when death messages are set to not be shown to the own/enemy team
- - `pet_death` (death of the player's pet)
- - `team_message` (message visible for the player's own team)
- - `other_team_message` (message invisible for the player's own team but not for other teams)
- `message_type`: the type of the message (fields: `message_type` (single) or `message_types` (array)):
- - `chat`
- - `system`
- - `game_info`

### Example

```json
{
	"type": "quilloforigin:scribe",
	"offhand": false,
	"hotbar": true,
	"message_condition": {
		"type": "quilloforigin:and",
		"conditions": [
			{
				"type": "quilloforigin:sent_by_entity",
				"entity_condition": {
					"type": "origins:power_active",
					"power": "origins:phantomize",
					"inverted": true,
					"comment": "Don't log the oooOOO Oo oOO oO OOO oOO's!"
				}
			},
			{
				"type": "quilloforigin:message_type",
				"message_type": "chat",
				"comment": "Redundant but for demonstration"
			},
			{
				"type": "quilloforigin:message_event",
				"message_events": [
					"regular",
					"me"
				]
			}
		]
	},
	"condition": {
		"type": "origins:status_effect",
		"effect": "minecraft:blindness",
		"inverted": true
	}
}
```