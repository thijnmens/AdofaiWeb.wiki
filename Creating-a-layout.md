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
All data is transferred via a websocket hosted by the mod. We can connect to the websocket by adding this snippet of code to the script tag, you should see a bunch of messages showing up in the console now, this means it's working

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