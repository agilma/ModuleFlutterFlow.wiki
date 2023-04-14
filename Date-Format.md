parameters `param` and `type`
* `param` variable date string
* `type` tampilan date yang akan dipakai

```
DateTime now = DateTime.now();
  String result = '';
  // date for send API
  if (type == 'date') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('yyyy-MM-dd').format(parse);
    } else {
      result = DateFormat('yyyy-MM-dd').format(now);
    }
    return result;
  }
  // date for UI
  else if (type == 'dateui') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('dd-MM-yyyy').format(parse);
    } else {
      result = DateFormat('dd-MM-yyyy').format(now);
    }
  }
  else if (type == 'time') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('HH:mm:ss').format(parse);
    } else {
      result = DateFormat('HH:mm:ss').format(now);
    }
    return result;
  } else if (type == 'datetime') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('dd-MM-yyyy [HH:mm]').format(parse);
    } else {
      result = DateFormat('dd-MM-yyy [HH:mm]').format(now);
    }
    return result;
  } else if (type == 'dateFirstMonth') {
    print('date first month');
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      DateTime date = DateTime(parse.year, parse.month, 1);
      result = DateFormat('dd-MM-yyyy').format(date);
    } else {
      DateTime date = DateTime(now.year, now.month, 1);
      result = DateFormat('dd-MM-yyyy').format(date);
    }
    return result;
  } else if (type == 'dateLastMonth') {
    print('date last month');
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      DateTime date = DateTime(parse.year, parse.month + 1, 0);
      result = DateFormat('dd-MM-yyyy').format(date);
    } else {
      DateTime date = DateTime(now.year, now.month + 1, 0);
      result = DateFormat('dd-MM-yyyy').format(date);
    }
    return result;
  }
  // Day
  else if (type == 'd') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('d').format(parse);
    } else {
      result = DateFormat('d').format(now);
    }
  } else if (type == 'dd') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('dd').format(parse);
    } else {
      result = DateFormat('dd').format(now);
    }
  }
  // End Day
  // Month
  else if (type == 'M') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('M').format(parse);
    } else {
      result = DateFormat('M').format(now);
    }
  } else if (type == 'MM') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('MM').format(parse);
    } else {
      result = DateFormat('MM').format(now);
    }
  }
  // End Month
  // Years
  else if (type == 'YY') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('YY').format(parse);
    } else {
      result = DateFormat('YY').format(now);
    }
  } else if (type == 'YYYY') {
    if (param != null) {
      DateTime parse = DateTime.parse(param);
      result = DateFormat('YYYY').format(parse);
    } else {
      result = DateFormat('YYYY').format(now);
    }
  }
  // End Years
  else {
    return result;
  }
```