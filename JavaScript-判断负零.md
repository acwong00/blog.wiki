```javascript
function isNegZero(n) {
  n = Number(n)
  return (n === 0) && (1 / n === -Infinity)
}
```