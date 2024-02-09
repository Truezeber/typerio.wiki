# Documentation

> [!NOTE]
> Last update: `v2.1.0`.

## `typerioConfig <Object>`

Default configuration object.

### Properties

```javascript
frames: ["▮", "▯"],
prefix: "",
speed: 75,
target: {},
clearingPolicy: true,
```

### Functions

```javascript
setDefaultConfig({
    newFrames: [string, string], // New default animation frames.
    newPrefix: string, //New default prefix.
    newSpeed: number, //New default typing speed (ms).
    newTarget: HTMLElement, //New default target HTML element.
    newClearingPolicy: boolean //New default clearing policy.
})
```

Changes default conifguration values. It's not needed to pass every value. In such case function holds the last value.

```javascript
getDefaultConfig()
```

Returns actuall default configuration as `<Object>`.

##  `typerioRender <Function>`

Main function used to run the animation.

```javascript
typerioRender(
  input, //Array of input objects.
  {
    frames: [string, string], //Animation frames.
    prefix: string, //Prefix.
    speed: number, //Typing speed (ms).
    target: HTMLelement, //Target HTML element.
    clearingPolicy: boolean, //Clearing policy.
  },
 callback: Function //Callback ran after the animation
)
```

Input object properties:

```javascript
{
    text: string, //Text which will be rendered.
    style: string, //Custom CSS class.
    HTMLelement: HTMLElement //HTML element inside of which text will be
}                            //rendered. Usually p or span
```

### Internal functions

- `isOdd (number: number)` - Checks if number is odd;
- `clearText(clearingValue: boolean, targetElement: HTMLElement)` - If bool is true, clears HTML element;
- `displayText(inputString: string, targetElement: HTMLElement)` - Places string in HTML element;
- `write(inputString: string, targetElement: HTMLElement, typingSpeed: number)` - Displays text letter by letter in a target HTML element at a specified speed with text animation.
- `render(inputTable: Array, targetElement: HTMLElement, typingSpeed: number)` - Iterates over an array of sentence objects and appends them to a target HTML element at a specified typing speed.
- `addPrefix(inputTable: Array, prefixValue: string)` - Adds a prefix to an array of sentence objects. If no prefix is provided, the function uses the default prefix from the text animation. If the prefix is an empty string, the function returns the original array.

## CSS

Every text rendered by typerio has assigned `typerio` class and in addition prefix has it's own `prefix` class.