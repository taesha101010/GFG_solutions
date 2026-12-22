## 01. Move all Negatives to End

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/move-all-negative-elements-to-end1813/1?source=explore)

### Problem Description

**Task:** Given an unsorted array arr[ ] having both negative and positive integers. Place all negative elements at the end of the array without changing the order of positive elements and negative elements.Note: Don't return any array, just in-place on the array.Examples:Input : arr[] = [1, -1, 3, 2, -7, -5, 11, 6 ]

#### Examples

##### Example 1

- **Output:**
```text
[7, 9, 10, 11, -5, -3, -4, -1]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 23:01:57
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void segregateElements(int[] arr) {
        
        ArrayList<Integer> pos = new ArrayList<>();
        ArrayList<Integer> neg = new ArrayList<>();
        
        for (int i = 0; i < arr.length; i++){
        
            if (arr[i] >= 0)
            {
                
               pos.add(arr[i]);
            }
            else{
            
                neg.add(arr[i]);
            }
            
            
        }
        
        int index = 0;
        
        for (int i = 0; i<pos.size(); i++){
            arr[index] = pos.get(i);
            index++;
        }
        
        for(int i = 0; i < neg.size(); i++){
            
            arr[index] = neg.get(i);
            index++;
        }
        
        
        
        
    }
}
```

*Generated on: 12/22/2026, 11:26:31 PM*