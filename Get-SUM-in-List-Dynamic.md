paramater `data` & `field`

```
int tmp = 0;
 data.forEach((dt) {
    int amount = int.parse(dt[field]);
    tmp += amount;
  });
  return tmp;
```