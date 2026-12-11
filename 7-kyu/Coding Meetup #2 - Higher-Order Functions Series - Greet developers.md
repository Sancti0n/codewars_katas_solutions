https://www.codewars.com/kata/58279e13c983ca4a2a00002a

## Python
```py
def greet_developers(lst): 
    for i in lst:
        i['greeting'] = "Hi "+i['firstName']+", what do you like the most about "+i['language']+"?"
    return lst
```

## JavaScript
```js
function greetDevelopers(list) {
  let i = 0;
  while (i<list.length) {
    list[i].greeting = "Hi "+list[i].firstName+", what do you like the most about "+list[i].language+"?";
    i++;
  }
  return list
}
```

## PHP
```php
function greet_developers($a) {
  $i = 0;
  while ($i<count($a)) {
    $a[$i]['greeting'] = "Hi ".$a[$i]['first_name'].", what do you like the most about ".$a[$i]['language']."?";
    $i++;
  }
  return $a;
}
```