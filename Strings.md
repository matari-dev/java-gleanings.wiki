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

[Alternate Solution](Alternative-Solutions#reverse-a-string)