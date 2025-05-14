# Count Sheep

Count how many times `true` occurs in the given array.

```Java
public static int countSheeps(Boolean[] arrayOfSheeps) {
    int total = 0;
    for (Boolean sheep : arrayOfSheeps) {
        if (sheep == null || !sheep) continue;
        total += 1;
    }
    return total;
}
```

[Alternate Solution](Alternative-Solutions#count-sheep)