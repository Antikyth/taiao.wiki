# Inventory
Each nest part is considered a block with an inventory which contains its egg, so hoppers, droppers, and similar modded systems can insert and extract eggs from the nest.

# Comparator output
If there is no chick in the nest, the comparator output represents the egg state. If there is a chick in the nest, the comparator output will represent how long the chick has been in the nest, ranging from `4` to `15`, with `15` meaning the chick will be ready to leave the nest in the next tick (if it can).

## No chick
| `contents`              | Description        | Output       |
|-------------------------|--------------------|--------------|
| `empty`                 | No egg or chick    | `0`          |
| `intact_egg`            | Incubating egg 1/3 | `1`          |
| `partially_cracked_egg` | Incubating egg 2/3 | `2`          |
| `cracked_egg`           | Incubating egg 3/3 | `3`          |

## Chick
| `contents` | Description             | Output       |
|------------|-------------------------|--------------|
| `chick`    | Just hatched            | `4`          |
| `chick`    | Growing older           | `5` ... `14` |
| `chick`    | Ready to leave the nest | `15`         |
