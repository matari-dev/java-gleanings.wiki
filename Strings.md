# Remove String Spaces

Remove spaces from a given string and return the new string.

Initially I solved it like so:
```java
    public static String noSpaceV1(final String x) {
        String[] arr = x.split(" ");
        return String.join("", arr);
    }
```

But then I wanted to solve it without using `split()`:
```java
public static String noSpace(final String x) {
  StringBuilder sb = new StringBuilder();
  for (char c : x.toCharArray()) {
     if ( c == ' ') continue;
     sb.append(c);
  }
  return sb.toString();
}
```

But of course, as per previous attempts, someone else solved it as a one-liner 😅

[Alternate Solution](Alternative-Solutions#remove-string-spaces)


# Reverse a String

Given a string reverse the characters in it.

```Java
    private static String solution(String str) {
        int pos = str.length() - 1;  // start at last position in array
        char[] newArr = new char[str.length()];
        for (char i : str.toCharArray()) {
            newArr[pos] = i;
            pos--;
        }

        return new String(newArr);
    }
```

[Alternate Solution](Alternative-Solutions#reverse-a-string)

# Repeat a String

Given a non-negative integer, `n` and a string `s`, repeat the string `n` number of times.

```Java
public static String repeatStrV1(final int repeat, final String string) {
    String[] arr = new String[repeat];
    Arrays.fill(arr, string);
    return String.join("", arr);
}
```

[Alternate Solution](Alternative-Solutions#repeat-a-string)

# Remove First and Last Character

Given a string, remove the first and last characters.

```Java
public static String remove(String str) {
    char[] strArr = str.toCharArray();
    char[] arr = new char[str.length() - 2];

    for (int i = 0; i < str.length() - 2; i++) {
        arr[i] = strArr[i+1];
    }
    return new String(arr);
}
```

[Alternate Solution](Alternative-Solutions#remove-first-and-last-character)
