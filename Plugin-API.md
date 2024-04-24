# Plugin API

Here all the functionality of the plugin api, all params are displayed

## Plugin API

### App

`App = ({ config, setConfig }) => JSX`

The App component is renderd on the screen when the plugin is selected, this should have all your config and setting the user can control.

| name | Type | Description |
| :--- | :----: | :--- |
| config | `object` | The config you set by the setConfig function   |
| setConfig | `fn(Object)` | Set any user config, merge the old config via `...config` to prevent overwrites |

Here a basic example

```tsx
const App = ({ config, setConfig }) => {
  return (
    <div>
      <label htmlFor="link">link: </label>
      <input
        name="link" 
        onChange={(e) => setConfig({ ...config, myLink: e.target.value }) } 
        value={config.myLink|| ""} 
      />
    </div>
  )
};
```

---

### manifest

`manifest = Object`

{description}

---

### init

`init = (config, deck) => function`

{description}

---

### onPress

`onPress = (params) => void`

This function fire when user click the button, this is the main piece of code to trigger something to happen, you can put anything here to trigger.  The most basic hello world example:

```tsx
export const onPress = () => {
    else alert("hello world");
};
```

#### params

`params: Object`

| name | Type | Description |
| :--- | :----: | :--- |
| config | `object` | see [`config`](#config-object) example bellow   |
| icon | `string` | Icon string e.g "on" or "default" |
| keyIndex | `number` | The current index of key this plugin is assigned |
| plugin | `string` | Your plugin name as seen by webdeck
| setIcon | `fn(string)` | see [`setIcon`](#seticon-fnstring--void) example bellow.
| title | `string` | Subtitle given to you plugin.

#### config

`config: Object`

The config is an object, and value can be set via the App controller. Example:

```tsx
export const onPress = ({ config }) => {
    if(config.myText) alert(config.myText);
    else alert("no text provided");
};

export const App = ({ config, setConfig }) => {
   return <input onChange={(e) => setConfig({ myText: e.target.value }) } value={config.myText|| ""} />
};
```

#### setIcon

`setIcon: fn(string) => void`

> 🟡 INFO- This requires icons to be configured in [`manifest`](#manifest--object) first.

This function set an icon to display, usually based on a condition:

```tsx
export const onPress = ({ setIcon }) => {
    if(true) setIcon("on");
};
```

---

### onPressDown 

`onPressDown = (config) => void`

{description}

---

### onPressUp

`onPressUp = (config) => void`

{description}

---