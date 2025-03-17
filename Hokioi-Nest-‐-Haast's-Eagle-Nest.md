# Item transfer
Fabric's item transfer API is used to implement storage functionality for eggs in the nest, so hoppers, droppers, and things added by other mods can insert, extract, and view the eggs in the nest.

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
