# Arrays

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