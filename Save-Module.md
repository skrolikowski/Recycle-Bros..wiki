## Setup
Love2D only allows reading and writing files from one single directory. You can read more on [this page](https://love2d.org/wiki/love.filesystem) for your Operating System's folder location. Furthermore, setting the `identity` property of Love2D's [conf](https://love2d.org/wiki/Config_Files) table will name the folder where your files will be stored.

For example, on a Mac your save files will be store in:
`/Users/{username}/Library/Application Support/LOVE/{identity}/{filename}.txt`

For **Recycle Bros.** we added a helper module named *Saver* to persist data across game sessions.

#### Path variables

| Name | Description |
|-|-|
| `{username}` | Your computer's user directory name. |
| `{identity}` | Set in [conf.lua](https://love2d.org/wiki/Config_Files) |
| `{filename}` | Set in the below example. |

## Usage
**Step 1)** Load Binser and our _Saver_ module.
```lua
Binser = require 'vendor.binser.binser'
Saver  = require 'src.toolbox.saver'
```

**Step 2)** Set up some helper methods to communicate with your save file.
```lua
function newGame()
    SAVE = Saver:save('filename', {
       foo = 'bar',
       bar = 'baz',
    })
end

function loadGame()
    if Saver:exists('filename') then
        SAVE = Saver:load('filename')
    else
        newGame()
    end
end

function saveGame(data)
    SAVE = Saver:save('filename', Util:merge(SAVE, data))
end
```

**Step 3)** Load game on startup.
```lua
function love.load()
    loadGame()
end
````

**Step 4)** Save game on the go (data will be merged in with existing data).
```lua
saveGame({ bar = 'foo' })
````

After the above save...:
```lua
{
    foo = 'bar',
    bar = 'foo'
}
```