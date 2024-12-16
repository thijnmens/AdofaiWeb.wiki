This page will guide you through the process of creating a layout. Programming knowledge is required, but if you need help you can always contact me.

### Before we start
For this tutorial I'll be using Javascript, it can run natively in the browser and won't need any extra configuration in OBS (or whatever other platform you are using). You can of course use another language, but if you know how to do that then you probably also know how to configure OBS in that regard.

### 1. Setting up a workspace
To get started with the layout we'll need a code editor or IDE, I'll be using the online Visual Studio Code website as it will not require us to install any programs, but of course any text editor can work (yes, even plain notepad). You can create the default html file simply by typing `doc` into the file and pressing enter. Then enter some script tags in the html body, it should look like this.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Example theme</title>
</head>
<body>
    <script lang="js">
    </script>
</body>
</html>
```

### 2. Connect to the websocket
All data is transferred via a websocket hosted by the mod. We can connect to the websocket by adding this snippet of code to the script tag, you should see a bunch of messages showing up in the console when you interact with the game, this means it's working.

```js
const websocket = new WebSocket("ws://localhost:4444/")
let isConnected = false

websocket.onopen = (e) => {
    isConnected = true
    console.log("Connected")
}

websocket.onclose = (e) => {
    isConnected = false
    console.log("Disconnected")
}

websocket.onmessage = (e) => {
    console.log(e)
}
```

### Parsing the data
All websocket responses follow the following schema

```json
{
    "type": "string",
    "modVersion": "string",
    "gameVersion": "string",
    "data": "object"
}
```

| Message   | Data             | type   | Description |
|-----------|------------------|--------|-------------|
| StartMap  | backgroundColor  | string | RGBA of the background |
|           | backgroundImage  | string | Filename of the level background |
|           | bpm              | float  | The base bpm of the level |
|           | countdownTicks   | int    | The amount of countdown ticks |
|           | difficulty       | int    | Difficulty of the level |
|           | levelArtist      | string | Artist of the level song |
|           | levelAuthor      | string | Author of the level |
|           | levelDescription | string | Description of the level |
|           | levelName        | string | Name of the level |
|           | levelPath        | string | Absolute path of the level file |
|           | levelTags        | string | Tags of the level |
|           | previewImage     | string | Filename of the cover file |
|           | seizureWarning   | bool   | If the level has a seizure warning |
|           | songFilename     | string | Filename of the audio file |
| LoadScene | scene            | string | Loaded scene<br/>Possible values: scnCLS, scnEditor, scnGame, scnLevelSelect, scnLevelSelectTaro, scnMinesweeper, scnSplash, scnTaroMenu0, scnTaroMenu1, scnTaroMenu2, scnTaroMenu3, scnVegaMenu, scnLoading |
| KeyDown   | keys             | int[]  | List of keycodes that were pressed |
| KeyUp     | keys             | int[]  | List of keycodes that were released |
| Hit       | hit              | string | Hit margin in string format<br/>Possible values: TooEarly, VeryEarly, EarlyPerfect, Perfect, LatePerfect, VeryLate, TooLate, Multipress, FailMiss, FailOverload, Auto, OverPress |

> [!TIP]
> You can use [https://www.toptal.com/developers/keycode/table](https://www.toptal.com/developers/keycode/table) to find the keycodes for a key (or vice-versa)

Don't worry about this too much, for this tutorial we will only be keeping track of the amount of keys we pressed, Let's start by converting the json to an object we can access, you can update the onmessage function with the following code
```js
...
websocket.onmessage = (e) => {
    const data = JSON.parse(e.data)
}
...
```

We now have a data object we can access, let's add a counter and increase it when there's a "KeyDown" event

```js
...

let keyCounter = 0

websocket.onmessage = (e) => {
    const message = JSON.parse(e.data)

    if (message.type === "KeyDown") {
        keyCounter += message.data.keys.length
    }
}
...
```

Let's not forget to reset the counter when you switch scenes


```js
...

let keyCounter = 0

websocket.onmessage = (e) => {
    const message = JSON.parse(e.data)

    if (message.type === "KeyDown") {
        keyCounter += message.data.keys.length
    }

    if (message.type === "LoadScene") {
        keyCounter = 0
    }
}
...
```

Great, we now have a counter that is keeping track of our keypresses. We do still need to show the counter however, so lets add that. We can add a H1 tag to the body and give it an ID, then we can reference this ID in the code to access the tag content and change it to our counter

```html

...
<body>
    <h1 id="keyCount">Press a key to start</h1>

    <script lang="js">
        ...
        websocket.onmessage = (e) => {
            const message = JSON.parse(e.data)

            if (message.type === "KeyDown") {
                keyCounter += message.data.keys.length
            }

            if (message.type === "LoadScene") {
                keyCounter = 0
            }

            document.getElementById("keyCount").innerHTML = keyCounter
        }
    </script>
...
```

Cool! It should all be working now. Try opening OBS and [[configuring the layout|Installing-a-layout]] if you haven't already, you'll be able to see when you press a key and see the number reset to 0 once you switch scenes (like loading a level)