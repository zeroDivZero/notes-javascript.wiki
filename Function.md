Regular:
```
function ratio(num, denom) {
    if (denom == 0) {
        return 0;
    };
    return (num / denom);
}
```

Assign to identifier:
```
const percentage = function(num, denom) {
    var result = ratio(num, denom) * 100;
    return result;
};
```

Arrow (preferred):
```
const roundStr = (num, denom) => {
    return percentage(num, denom).toFixed(2);
}
```

`console.log(roundStr(23, 30));`

If only 1 param, can omit `()`, if body is single return expression, can omit `return` and `{}`:

`const double = num => num * 2;`
