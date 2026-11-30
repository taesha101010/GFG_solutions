## 01. Two Sum - Pair with Given Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/key-pair5616/1)

### Problem Description

**Task:** Given an array arr[] of integers and another integer target. Determine if there exist two distinct indices such that the sum of their elements is equal to the target.Examples:Input: arr[] = [0, -1, 2, -3, 1], target = -2

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** No pair is possible as only one element is present in arr[]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 10:37:47
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    boolean twoSum(int arr[], int target) {
        Arrays.sort(arr);
        
        int i = 0;
        int j = arr.length-1;
        
        
        while(i<j){
            int sum = arr[i] + arr[j];
            
            if (sum == target){
                return true;
            
            }
            
            else if (sum < target){
                
                i++;
            }
            else{j--;}
            
            
        }
        
        return false;
        
     
        
    }
}
```

*Generated on: 30/11/2026, 10:38:21 am*