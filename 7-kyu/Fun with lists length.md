https://www.codewars.com/kata/581e476d5f59408553000a4b

## PHP
```php
function length($head) {
  $c = 0;
  while ($head != NULL) {
    $c++;
    $head = next($head);
  }
  return $c;
}
```

## Python
```py
def length(head): 
    c = 0
    while head != None:
        c += 1
        head = head.next
    return c
```

## JavaScript
```js
function length(head) {
  let c = 0;
  while (head != null) {
    c++;
    head = head.next;
  }
  return c;
}
```