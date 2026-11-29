https://www.codewars.com/kata/599da159a30addffd00000af

## JavaScript
```js
function collision(x1, y1, radius1, x2, y2, radius2) {
  const d = ((x2-x1)**2 + (y2-y1)**2)**.5
  const radiusSum = radius1 + radius2
  return d <= radiusSum
}
```

## Python
```py
def collision(x1, y1, radius1, x2, y2, radius2):
    return (x2-x1)**2 + (y2-y1)**2 <= (radius1 + radius2)**2
```

## TypeScript
```ts
export function collision(x1: number, y1: number, r1: number, x2: number, y2: number, r2: number):boolean {
  return (x2-x1)**2 + (y2-y1)**2 <= (r1 + r2)**2;
}
```