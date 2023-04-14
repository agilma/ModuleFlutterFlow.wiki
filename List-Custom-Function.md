### Object List to String List

paramater `data` & `type`

```
List<String> tmp = [];
data.forEach((dt) {
  tmp.add(dt['type']);
});
return tmp;
```

***

### Get SUM from List Dynamic

paramater `data` & `field`

```
int tmp = 0;
 data.forEach((dt) {
    int amount = int.parse(dt[field]);
    tmp += amount;
  });
  return tmp;
```