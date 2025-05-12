# Reverse a String

Given a string reverse the characters in it.

## What I did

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

# Repeat a String

Given a non-negative integer, `n` and a string `s`, repeat the string `n` number of times.

## What I did

```Java
public static String repeatStrV1(final int repeat, final String string) {
    String[] arr = new String[repeat];
    Arrays.fill(arr, string);
    return String.join("", arr);
}
```

[Alternate Solution](Alternative-Solutions#reverse-a-string)