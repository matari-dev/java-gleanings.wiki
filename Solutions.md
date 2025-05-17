# Booleans

## Count Sheep

I really like the use of `Boolean.TRUE`  
I'll have to read up on it ► [Difference Between Boolean.TRUE and true in Java](https://www.baeldung.com/java-boolean-true-primitive-vs-constant)  

```Java
public int countSheeps(Boolean[] arrayOfSheeps) {
  int count = 0;
  for(Boolean sheep : arrayOfSheeps) {
    // using Boolean.TRUE first to avoid NPE
    if(Boolean.TRUE.equals(sheep)) {
      count++;
    }
  }
  return count;
}
```

[Return](Booleans#count-sheep)

# Arrays

## Convert number to reversed array of digits

```Java
public static int[] digitize(long n) {
    // convert long int to string
    String str = Long.toString(n);

    int numOfDigits = str.length();

    // set (pos)ition to last index in array
    int pos = numOfDigits - 1;

    int[] newArr = new int[numOfDigits];

    // iterate through chars from beginning of stringified long int
    for (int i = 0; i < numOfDigits; i++) {
        // place first char from long int in
        // last index of newArr
        newArr[pos] = str.charAt(i) - '0';

        // move position backwards one
        pos -= 1;
    }
    return newArr;
}
```



## Find Smallest Integer

```Java
import java.util.Arrays;
public class SmallestIntegerFinder {
    public static int findSmallestInt(int[] args) {
        Arrays.sort(args);
        return args[0];
    }
}
```

[Return](Arrays#find-smallest-integer)

# Strings

## Remove String Spaces

```Java
static String noSpace(final String x) {
  return x.replace(" ", "");
}
```
[Return](Strings#remove-string-spaces)

## Reverse a String

```Java
public static String solution(String str) {
    return new StringBuilder(str).reverse().toString();
}
```

[Return](Strings#reverse-a-string)

## Repeat a String

```Java
class Solution {
  static String repeatStr(int repeat, String string) {
    return string.repeat(repeat);
  }
}
```

[Return](Strings#repeat-a-string)

## Return First and Last Character

```Java
public class RemoveChars {
    public static String remove(String str) {
        return str.substring(1, str.length() - 1);
    }
}
```

[Return](Strings#remove-first-and-last-character)