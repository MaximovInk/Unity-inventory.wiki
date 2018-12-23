# Enums

## ITEM_TYPE

| Key | Description |
|-|-|
| None | Usual item |
| Weapon | Weapon item |
| Eat | Eat item |

## USE_TYPE

| Key | Description | Value |
|-|-|-|
| EQUIP | Equip weapon/clothes | index `int` |
| HEAL| Restore/Damage health | Value `float` |
| EAT | Eat food | Add/Subtract satiety `float` |
| DRINK | Drink water | Add/Subtract thirst `float` |
| CHANGE| Turn item to another item | Index in database `int` |

## ITEM_RARITY

| Key |
|-|
| BROKEN |
| NORMAL |
| RARE |
| EPIC_RARE |
| FANTASTIC |
