Welcome to the major-jam-3 wiki!

- [Controls](#controls)
- [Formulas](#formulas)

## Controls
### Title Screen
| Key(s) | Description |
|-|-|
|`space`|Play game|

### Game Screen
| Key(s) | Description |
|-|-|
| `up/down`|control pink robot|
|`w/s`| Control yellow robot|
|`p`| Pause/unpause game |
|`esc`|Quit game|

## Formulas
| Event | Description| Formula |
|-|-|-|
|**tick**|Delay between ticks.|`0.95^x + 0.75`||
|**points**|Maximum number of points for this wave.|`floor(10 * (x ^ 1.15))`|

> Where `x` = wave number.