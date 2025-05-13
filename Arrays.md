# Find Smallest Integer

Return the smallest integer in a given array

```Java
 public static int findSmallestInt(int[] arr) {
     int smallest = arr[0];
     for (int i : arr) {
        if (smallest > i) smallest = i;
     }
     return smallest;
 }
```

[Alternate Solution](Alternative-Solutions#find-smallest-integer)