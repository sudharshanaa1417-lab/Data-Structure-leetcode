# 2351. First Letter to Appear Twice

- **Difficulty:** Easy
- **Screenshot:** `Leetcode 2351.jpg`

## Java Solution
```java
class Solution {
    public char repeatedCharacter(String s) {
        boolean[] visited = new boolean[26];
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (visited[ch - 'a']) {
                return ch;
            } else {
                visited[ch - 'a'] = true;
            }
        }
        return ' ';
    }
}
```