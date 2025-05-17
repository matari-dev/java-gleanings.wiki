# Convert number to reversed array of digits

Given non-negative number (*long int*), return array of the number's digits in reverse order  
[Original Kata](https://www.codewars.com/kata/5583090cbe83f4fd8c000051)  

[Solution]()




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