# Comparator output
If there is no chick in the nest, the comparator output represents the egg state:
| Egg stage (`egg`)    | Output |
|----------------------|--------|
| `none`               | 0      |
| `intact`             | 1      |
| `partially_cracked`  | 2      |
| `cracked`            | 3      |

If there is a chick in the nest, the comparator output will represent how long the chick has been in the nest, ranging from `4` to `15`, with `15` meaning the chick will be ready to leave the nest in the next tick (if it can).