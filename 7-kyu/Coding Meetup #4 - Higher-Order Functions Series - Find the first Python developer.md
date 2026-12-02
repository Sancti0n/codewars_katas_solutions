https://www.codewars.com/kata/5827bc50f524dd029d0005f2

## JavaScript
```js
function getFirstPython(list) {
  for (let i=0;i<list.length;i++) {
    if (list[i]['language'] === 'Python') {
      return list[i]['firstName']+", "+list[i]['country']
    }
  }
  return "There will be no Python developers"
}
```

## Python
```py
def get_first_python(users):
    for i in users:
        if i['language'] == 'Python':
            return i['first_name']+", "+i['country']
    return "There will be no Python developers"
```

## PHP
```php
function get_first_python($a) {
  for ($i=0;$i<count($a);$i++) {
    if ($a[$i]['language'] === 'Python') {
      return $a[$i]['first_name'].", ".$a[$i]['country'];
    }
  }
  return "There will be no Python developers";
}
```