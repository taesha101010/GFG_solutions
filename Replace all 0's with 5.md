## 01. Replace all 0's with 5

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/replace-all-0s-with-5/1?source=explore)

### Problem Description

**Task:** You are given an integer n. You need to convert all zeroes of n to 5. Examples:Input: n = 1004

#### Examples

##### Example 1

- **Output:**
```text
1554
```
- **Explanation:** There are two zeroes in 1004 on replacing all zeroes with 5, the new number will be 1554.

##### Example 2

- **Input:**
```text
n = 121
```
- **Output:**
```text
121
```
- **Explanation:** Since there are no zeroes in 121, the number remains as 121.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(k)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-19 21:39:49
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int convertFive(int n) {
        
        
        if(n == 0){
            return 5;
        }
        
        
        int ans = 0;
        int place = 1;
        
        
        
        while(n>0){
            
            int last = n%10;
             
             if(last == 0){
                 last = 5;
                 
             }
             ans = ans + last * place;

             place = place * 10;
             n = n/10;
             
           
             
        }
        
        return ans;
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-19 21:29:02
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int convertFive(int n) {
        
        
        if(n == 0){
            return 5;
        }
        
        
        int ans = 0;
        int place = 1;
        
        
        
        while(n>0){
            
            int last = n%10;
             
             if(last == 0){
                 last = 5;
                 
             }
             ans = ans + last * place;

             place = place * 10;
             n = n/10;
             
           
             
        }
        
        return ans;
        
    }
}
```

*Generated on: 12/19/2026, 9:57:54 PM*