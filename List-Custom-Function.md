### Object List to String List

paramater `data` & `type`

```
List<String> tmp = [];
data.forEach((dt) {
  tmp.add(dt['type']);
});
return tmp;
```