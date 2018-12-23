# ItemBase
It is asset. Contains only constant values.

### Variables
| Variable | Type | |
| ------------------ | ------------------ | ------------------ |
| ID | `uint` | <del>useless </del> identificator item |
| Sprite | `Sprite` | Icon |
| DroppedSprite | `Sprite` | Icon in world |
| Type | [`ITEM_TYPE`](Enums#item_type) | Now it useless |
| Rarity | [`ITEM_RARITY`](Enums#item_rarity) | Rarity of item |
| Description | `string` | Description of item |
| Weight | `float` | Item weight |
| MaxStack | `uint` | Max count items in slot |
| MaxCondition | `uint` | Max condition of item |
| UseFunctions | `List<`[`UseFunction`](UseFunctions)`>` | Actions in tooltip |


### Methods

| Method| Args | |
|------------------ | ------------------ | ------------------ |
| Use |`ind` id, `Slot` from | Send use function to EventManager |
