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

You can find references to the different data formats below

| Message   | Data             | type   | Description |
|-----------|------------------|--------|-------------|
| StartMap  | backgroundColor  | string | |
|           | backgroundImage  | string | |
|           | bpm              | float  | |
|           | countdownTicks   | int    | |
|           | difficulty       | int    | |
|           | levelArtist      | string | |
|           | levelAuthor      | string | |
|           | levelDescription | string | |
|           | levelName        | string | |
|           | levelPath        | string | |
|           | levelTags        | string | |
|           | previewImage     | string | |
|           | seizureWarning   | bool   | |
|           | songFilename     | string | |
| LoadScene | scene            | string | |
| KeyDown   | keys             | int[]  | List of keycodes that were pressed |
| KeyUp     | keys             | int[]  | List of keycodes that were released |
| Hit       | hit              | string | Hit margin in string format<br/>Possible values: TooEarly, VeryEarly, EarlyPerfect, Perfect, LatePerfect, VeryLate, TooLate, Multipress, FailMiss, FailOverload, Auto, OverPress |

> [!TIP]
> You can use [https://www.toptal.com/developers/keycode/table](https://www.toptal.com/developers/keycode/table) to find the keycodes for a key (or vice-versa)