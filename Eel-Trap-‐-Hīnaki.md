# Comparator output
The comparator output from the front half is based on the bait inside, whether there is a trapped animal inside, and whether the trap is waterlogged (i.e., active).

The back half has no comparator output.

- Even outputs mean there is no animal trapped inside, odd outputs mean there is an animal trapped inside.
- The output increases based on the bait inside in this order:
  1. Empty / no bait
  2. Other bait, which is neither frogspawn nor a wētā
  3. Frogspawn used as bait
  4. A wētā used as bait
- The output is `0`-`7` if the trap is not waterlogged (i.e., inactive), `8`-`15` if the trap is waterlogged (i.e., active).

| Bait      | Trapped animal | Not waterlogged | Waterlogged |
|-----------|----------------|-----------------|-------------|
| None      | No             | 0               | 8           |
|           | Yes            | 1               | 9           |
| Other     | No             | 2               | 10          |
|           | Yes\*          | 3\*             | 11\*        |
| Frogspawn | No             | 4               | 12          |
|           | Yes\*          | 5\*             | 13\*        |
| Wētā      | No             | 6               | 14          |
|           | Yes\*          | 7\*             | 15\*        |

_\*not possible naturally_