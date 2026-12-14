https://www.codewars.com/kata/65126d52a5de2b11c94096d2

## Python
```py
def closing_in_sum(n):
    s, somme = str(n), 0
    for i in range(len(s)//2):
        somme += int(s[i] + s[-i-1])
    return somme if len(s)%2 < 1 else somme + int(s[len(s)//2])
```

## JavaScript
```js
function closingInSum(n) {
  let s = n.toString(), somme = 0;
  for (let i=0;i<Math.trunc(s.length/2);i++) {
    somme += +(s[i] + s[s.length-i-1]);
  }
  return s.length%2 < 1 ? somme : somme + +s[Math.trunc(s.length/2)];
}
```

## Java
```java
public class Solution {
    public static int closingInSum(long n) {
        String s = String.valueOf(n);
        int somme = 0;
        for (int i=0;i<s.length()/2;i++) {
            somme += Integer.parseInt("" + s.charAt(i) + s.charAt(s.length()-i-1));
        }
        return s.length()%2 < 1 ? somme : somme + s.charAt(s.length()/2) - '0';
    }
}
```