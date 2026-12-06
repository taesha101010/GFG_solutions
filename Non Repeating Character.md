## 01. Non Repeating Character

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1)

### Problem Description

**Task:** Given a string s consisting of lowercase English Letters. return the first non-repeating character in s. If there is no non-repeating character, return '$'.Examples:Input: s = "geeksforgeeks"

#### Examples

##### Example 1

- **Output:**
```text
'f'
```
- **Explanation:** In the given string, 'f' is the first character in the string which does not repeat.Input: s = "racecar"Output: 'e'Explanation: In the given string, 'e' is the only character in the string which does not repeat.Input: s = "aabbccc"Output: '$'Explanation: All the characters in the given string are repeating.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 21:56:04
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public char nonRepeatingChar(String s) {
        // code here
        
        HashMap <Character,Integer> map = new HashMap<>();
        
        for (int i = 0; i< s.length(); i++){
            char ch = s.charAt(i);
            
            map.put(ch,map.getOrDefault(ch,0)+1);
        }
        
        for (int i = 0; i< s.length(); i++){
            char ch = s.charAt(i);
            
            if (map.get(ch) == 1){
                return ch;
            }
        }
        return '$';
        
    }
}
```

*Generated on: 6/12/2026, 9:56:33 pm*