# Comparator output
The comparator output from the front half is based on the bait inside, whether there is a trapped animal inside, and whether the trap is waterlogged (i.e., active).

The back half has no comparator output.

- Outputs `0` to `3` and `8` to `11` mean there is no animal trapped inside
- Outputs `4` to `7` and `12` to `15` mean there is an animal trapped inside
- The output increases based on the bait inside in this order:
  1. Empty / no bait
  2. Other bait, which is neither frogspawn nor a wētā
  3. Frogspawn used as bait
  4. A wētā used as bait
- The output is `0`-`7` if the trap is not waterlogged (i.e., inactive), `8`-`15` if the trap is waterlogged (i.e., active).

| Bait        | Trapped animal | Not waterlogged | Waterlogged |
|-------------|----------------|-----------------|-------------|
| None        | No             | 0               | 8           |
| Other       | No             | 1               | 9           |
| Frogspawn   | No             | 2               | 10          |
| Wētā        | No             | 3               | 11          |
|             |                |                 |             |
| None        | Yes            | 4               | 12          |
| Other\*     | Yes\*          | 5\*             | 13\*        |
| Frogspawn\* | Yes\*          | 6\*             | 14\*        |
| Wētā\*      | Yes\*          | 7\*             | 15\*        |

_\*not possible naturally_