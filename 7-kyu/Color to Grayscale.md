https://www.codewars.com/kata/649c4012aaad69003f1299c1

## JavaScript
```js
function rgbToGrayscale(color) { 
  let cleanHex = color.replace('#', '').toUpperCase();
  
  let r = parseInt(cleanHex.substring(0, 2), 16);
  let g = parseInt(cleanHex.substring(2, 4), 16);
  let b = parseInt(cleanHex.substring(4, 6), 16);
  
  let y = 0.299 * r + 0.587 * g + 0.114 * b;
  let yRounded = Math.round(y);
  let yHex = yRounded.toString(16).toUpperCase().padStart(2, '0');
  
  return `#${yHex}${yHex}${yHex}`;
}
```

## Python
```py
def rgb_to_grayscale(color):
    r = int(color[1:3], 16)
    g = int(color[3:5], 16)
    b = int(color[5:7], 16)
    
    y = 0.299 * r + 0.587 * g + 0.114 * b
    y_rounded = round(y)
    y_hex = f"{y_rounded:02X}"

    return f"#{y_hex}{y_hex}{y_hex}"
```