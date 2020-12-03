Welcome to the major-jam-3 wiki!

- [Controls](#controls)
- [Color Palette](#color-palette)
- [Formulas](#formulas)

## Controls
### Title Screen
| Key(s)  | Description |
| ------- | ----------- |
| `space` | Play game   |
| `esc`   | Exit game   |

### Game Screen
| Key(s)    | Description          |
| --------- | -------------------- |
| `up/down` | Control pink robot   |
| `w/s`     | Control yellow robot |
| `p`       | Pause/unpause game   |
| `esc`     | Exit game            |

### Game Over Screen
| Key(s)  | Description |
| ------- | ----------- |
| `r`     | Retry       |
| `esc`   | Exit game   |

## Color Palette
[WLK44 V2 PALETTE](https://lospec.com/palette-list/wlk44-v2)

![](https://lospec.com/palettes/wlk44-v2/db-analysis.png)

## Formulas
| Event | Description| Formula |
|-|-|-|
|**tick**|Delay between ticks.|`0.95^x + 0.75`||
|**points**|Maximum number of points for this wave.|`floor(10 * (x ^ 1.15))`|

> Where `x` = wave number.