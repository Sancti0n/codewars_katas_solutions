https://www.codewars.com/kata/582746fa14b3892727000c4f

## Python
```py
def count_developers(lst):
    c = 0
    for i in lst:
        if i['continent'] == 'Europe' and i['language'] == 'JavaScript': c+= 1
    return c
```

## JavaScript
```js
function countDevelopers(list) {
  let c = 0;
  for (let i=0;i<list.length;i++) {
    if (list[i]['continent'] === 'Europe' && list[i]['language'] === 'JavaScript') c += 1;
  }
  return c
}
```

## PHP
```php
function count_developers($l) {
  $c = 0;
  for ($i=0;$i<count($l);$i++) {
    if ($l[$i]['continent'] === 'Europe' && $l[$i]['language'] === 'JavaScript') $c += 1;
  }
  return $c;
}
```