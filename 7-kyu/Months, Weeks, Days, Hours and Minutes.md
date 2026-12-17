https://www.codewars.com/kata/5b2a10fe9e40b9b43d00008c

## JavaScript
```js
function displayValue(value) {
  const units = ["month", "week", "day", "hour", "minute"];
  const divisors = [40320, 10080, 1440, 60, 1];
  const parts = [];
  let remaining = value;
  for (let i=0;i<units.length;i++) {
    const count = Math.floor(remaining / divisors[i]);
    remaining -= count * divisors[i];
    if (count > 0) {
      const plural = count === 1 ? "" : "s";
      parts.push(`${count} ${units[i]}${plural}`);
    }
  }
  return parts.join(" ");
}
```