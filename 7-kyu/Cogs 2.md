https://www.codewars.com/kata/59e72bdcfc3c4974190000d9

## Python
```py
def cog_RPM(cogs, n):
    v_first = (cogs[n]/cogs[0])*((-1)**n)
    v_last = (cogs[n]/cogs[-1]) * ((-1)**(len(cogs) - 1 - n))
    return [v_first, v_last]
```

## JavaScript
```js
function cogRpm(cogs, n) {
  return [
    cogs[n]/cogs[0]*(n%2 ? -1 : 1),
    cogs[n]/cogs[cogs.length-1]*((cogs.length - n)%2 ? 1 : -1)
  ]
}
```

## Java
```java
public class Dinglemouse {
  public static double[] cogRpm(final int[] cogs, final int n) {
    return new double[] {
      (double) cogs[n]/cogs[0]*(n%2 > 0 ? -1 : 1),
      (double) cogs[n]/cogs[cogs.length-1]*((cogs.length - n)%2 > 0 ? 1 : -1)
      };
  }
}
```

## PHP
```php
function cogRpm(array $cogs, int $n): array {
  $v_first = ($cogs[$n]/$cogs[0])*((-1)**$n);
  $v_last = ($cogs[$n]/$cogs[count($cogs)-1]) * ((-1)**(count($cogs) - 1 - $n));
  return [$v_first, $v_last];
}
```