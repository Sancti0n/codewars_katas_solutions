https://www.codewars.com/kata/583af10620dda4da270000c5

## Python
```py
def merge_arrays(a, b):
    l = max(len(a), len(b))
    t = []
    for i in range(l):
        if i<len(a):
            t.append(a[i])
        if i<len(b):
            t.append(b[i])
    return t
```

## JavaScript
```js
function mergeArrays(a, b) {
  let l = Math.max(a.length, b.length);
  let t = [];
  for (let i=0;i<l;i++) {
    if (i<a.length) {
      t.push(a[i]);
    }
    if (i<b.length) {
      t.push(b[i]);
    }
  }
  return t;
}
```