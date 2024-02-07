# Documentation

## `textAnimation <Object>`

Configuration object.

### Properties

```javascript
frames: ["x", "y"],
prefix: "",
```
### Functions

- `setFrames([frame1: string, frame2: string]);` - Set animation frames;
- `SetDefaultPrefix(prefix: string);` - Set default prefix;
- `getFrames();` - Get animation frames;
- `getDefaultPrefix();` - Get default prefix;

## `renderText <Function>`

Rendering function.

### Arguments

- `input <Array>` - Objects with properties: `text <string>`, `style <string>`, `isInline <boolean>`;
- `target <HTMLElement>` - Element where text will be typed;
- `speed <number>` - Speed of typing effect in ms;
- `willClear <boolean>` - If true, every element inside of the target will be deleted;
- `prefix <string>` - Optional, custom prefix;

### Internal functions

- `isOdd (number: number)` - Checks if number is odd;
- `clearText(needToClear: boolean, targetElement: HTMLElement)` - If bool is true, clears HTML element;
- `displayText(inputString: string, target: HTMLElement)` - Places string in HTML element;
- `write(inputString: string, target: HTMLElement, speed: number)` - Displays text letter by letter in a target HTML element at a specified speed with text animation.
- `render(inputTable: Array, targetElement: HTMLElement, typingSpeed: number)` - Iterates over an array of sentence objects and appends them to a target HTML element at a specified typing speed.
- `addPrefix(inputTable: Array, prefix: string = textAnimation.getDefaultPrefix())` - Adds a prefix to an array of sentence objects. If no prefix is provided, the function uses the default prefix from the text animation. If the prefix is an empty string, the function returns the original array.