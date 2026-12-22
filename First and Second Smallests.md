## 01. First and Second Smallests

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-the-smallest-and-second-smallest-element-in-an-array3226/1?source=explore)

### Problem Description

**Task:** Given an array, arr[] of integers, your task is to return the smallest and second smallest element in the array. If the smallest and second smallest do not exist, return -1.Examples:Input: arr[] = [2, 4, 3, 5, 6]

#### Examples

##### Example 1

- **Output:**
```text
[-1]
```
- **Explanation:** Only element is 1 which is smallest, so there is no second smallest element.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 23:16:41
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public ArrayList<Integer> minAnd2ndMin(int[] arr) {
        int smallest = Integer.MAX_VALUE;
        int secondSmallest = Integer.MAX_VALUE;
        
        ArrayList<Integer> res = new ArrayList<>();
        
        
        
        for (int i = 0; i < arr.length; i++){
             if (arr[i] < smallest){
                 secondSmallest = smallest;
                 smallest = arr[i];
                 
             }
             
             else if (arr[i] > smallest && arr[i] < secondSmallest){
             
                 secondSmallest = arr[i];
             }
             
             
        }
        
        if (secondSmallest == Integer.MAX_VALUE) {
            res.add(-1);
            return res;
        }
        
        res.add(smallest);
        res.add(secondSmallest);
        return res;
        
    }
}
```

*Generated on: 12/22/2026, 11:25:51 PM*