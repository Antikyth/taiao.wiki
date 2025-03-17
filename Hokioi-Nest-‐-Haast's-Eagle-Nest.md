The nest for a Hokioi (default name)/Haast's Eagle (name with the English Names built-in resource pack enabled).

Each nest has four parts/corners/blocks. Each corner can be empty, or it can have an egg, or a chick.

# Eggs
Hokioi/Haast's eagle eggs are incubated while in the nest. Each random tick for each corner of the nest there is a 1/25 chance for an egg in that corner to incubate. When the final egg stage is incubated, the egg hatches.

| `contents` block state  | Item name                    | Item ID                                    |
|-------------------------|------------------------------|--------------------------------------------|
| `intact_egg`            | Hokioi Egg                   | `taiao:haasts_eagle_egg`                   |
| `partially_cracked_egg` | Partially Cracked Hokioi Egg | `taiao:partially_cracked_haasts_eagle_egg` |
| `cracked_egg`           | Cracked Hokioi Egg           | `taiao:cracked_haasts_eagle_egg`           |

## Item transfer
Fabric's item transfer API is used to implement storage functionality for eggs in the nest, so hoppers, droppers, and things added by other mods can insert, extract, and view the eggs.

# Comparator output
If there is no chick in the nest, the comparator output represents the egg state. If there is a chick in the nest, the comparator output will represent how long the chick has been in the nest, ranging from `4` to `15`, with `15` meaning the chick will be ready to leave the nest in the next tick (if it can).

## No chick
| `contents` block state  | Description        | Output       |
|-------------------------|--------------------|--------------|
| `empty`                 | No egg or chick    | `0`          |
| `intact_egg`            | Incubating egg 1/3 | `1`          |
| `partially_cracked_egg` | Incubating egg 2/3 | `2`          |
| `cracked_egg`           | Incubating egg 3/3 | `3`          |

## Chick
| `contents` block state | Description             | Output       |
|------------------------|-------------------------|--------------|
| `chick`                | Just hatched            | `4`          |
| `chick`                | Growing older           | `5` ... `14` |
| `chick`                | Ready to leave the nest | `15`         |
