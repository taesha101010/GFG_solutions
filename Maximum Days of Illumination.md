## 01. Maximum Days of Illumination

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/fighting-the-darkness3949/1?source=explore)

### Problem Description

**Task:** Given an array arr[] representing the size of candles which is reduced by 1 unit each day. The room is illuminated using all the present candles. Find the maximum number of days the room will stay illuminated (at least one candle having a size greater than 0)Examples:Input: arr[] = [1, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** The candle's length is reduced by 1 in first day. So, at the end of day 1: Sizes would be [0 0 1], So, at end of second day: Sizes would be [0 0 0]. This means the room was illuminated for 2 days.Input: arr[] = [2, 3, 4, 2, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 23:14:04
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int maxDays(int arr[]) {
        // code here
         int max = 0;
        
        for(int i = 0; i < arr.length;i++){
            if (arr[i] > max){
                max = arr[i];
            }
            
        }
        
        return max;
    }
}
```

*Generated on: 12/21/2026, 11:16:29 PM*