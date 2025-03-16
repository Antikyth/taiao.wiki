# Inventory
Each nest part is considered a block with an inventory which contains its egg, so hoppers, droppers, and similar modded systems can insert and extract eggs from the nest.

# Comparator output
If there is no chick in the nest, the comparator output represents the egg state. If there is a chick in the nest, the comparator output will represent how long the chick has been in the nest, ranging from `4` to `15`, with `15` meaning the chick will be ready to leave the nest in the next tick (if it can).

## No chick
| Egg state (`egg`)    | Output |
|----------------------|--------|
| `none`               | `0`    |
| `intact`             | `1`    |
| `partially_cracked`  | `2`    |
| `cracked`            | `3`    |

## Chick
| Description              | Output      |
|--------------------------|-------------|
| Just hatched             | `4`         |
| ...                      | `5` to `13` |
| Almost ready to leave nest    | `14`        |
| Ready to leave nest | `15`        |

