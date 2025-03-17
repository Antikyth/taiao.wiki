# Inventory
The front half of the trap is considered an inventory containing its bait, so hoppers, droppers, and similar modded systems can insert and extract bait. For example, hoppers with bait can be placed on top of the front half of the trap to automatically refill bait.

# Comparator output
The comparator output from the front half is based on the bait inside, whether there is a trapped animal inside, and whether the trap is waterlogged (i.e., active).

The back half has no comparator output.

- Outputs `0` to `3` and `8` to `11` mean there is no animal trapped inside
- Outputs `4` to `7` and `12` to `15` mean there is an animal trapped inside
- The output increases based on the bait inside in this order:
  1. Empty / no bait
  2. Foods not in the `c:bugs` tag
  3. Non-foods not in the `c:bugs` tag (with the default `taiao:hiinaki_bait`, this is frogspawn)
  4. Items in the `c:bugs` tag (in Taiao this includes just wētā)
- The output is `0`-`7` if the trap is not waterlogged (i.e., inactive), `8`-`15` if the trap is waterlogged (i.e., active).

## Without a trapped animal
| Bait                | Not waterlogged | Waterlogged |
|---------------------|-----------------|-------------|
| None                | 0               | 8           |
| Non-bug non-foods   | 1               | 9           |
| Non-bug foods       | 2               | 10          |
| `c:bugs`            | 3               | 11          |

## With a trapped animal
| Bait                | Not waterlogged | Waterlogged |
|---------------------|-----------------|-------------|
| None                | 4               | 12          |
| Non-bug non-foods\* | 5               | 13          |
| Non-bug foods\*     | 6               | 14          |
| `c:bugs`\*          | 7               | 15          |

_\*not possible naturally_