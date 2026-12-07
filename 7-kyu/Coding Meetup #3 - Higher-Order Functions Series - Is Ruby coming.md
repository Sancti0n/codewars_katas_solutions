https://www.codewars.com/kata/5827acd5f524dd029d0005a4

## Python
```py
def is_ruby_coming(lst): 
    a = False 
    for i in lst:
        if i['language'] == 'Ruby': 
            a = True
            break
    return a
```

## PHP
```php
function is_ruby_coming($a) {
  $b = false;
  for ($i=0;$i<count($a);$i++) {
    if ($a[$i]['language'] == 'Ruby') {
      $b = true;
      break;
    }
  }
  return $b;
}
```

## JavaScript
```js
function isRubyComing(list) {
  let a = false;
  for (let i=0;i<list.length;i++) {
    if (list[i]['language'] === 'Ruby') {
      a = true;
      break
    }
  }
  return a
}
```