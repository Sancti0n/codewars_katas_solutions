https://www.codewars.com/kata/596b8a3fc4cb1de46b000001

## Python
```py
def center(strng, width, fill=' '):
    if width <= len(strng):
        return strng
    l = width - len(strng)
    f = fill*(l//2)
    return fill*(l//2 + 1) + strng + f if l%2 else f + strng + f
```

## JavaScript
```js
function center (strng, width, fill = ' ') {
  if (width <= strng.length) {
    return strng;
  }
  let l = width - strng.length;
  let f1 = fill.repeat(Math.floor(l/2));
  let f2 = fill.repeat(Math.ceil(l/2));
  return l%2 ? `${f2}${strng}${f1}` : `${f1}${strng}${f1}`;
}
```