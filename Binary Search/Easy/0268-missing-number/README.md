# 268. Missing Number

**Difficulty:** Easy  
**Category:** Binary Search  
**Topics:** Array, Hash Table, Math, Binary Search, Bit Manipulation, Sorting  
**Problem:** https://leetcode.com/problems/missing-number/

| Solution | Runtime | Memory | Time | Space | Solved |
| --- | --- | --- | --- | --- | --- |
| [C++](./0268-missing-number.cpp) | 0 ms (beats 100%) | 22.1 MB (beats 8.9%) | - | - | 2026-12-29 |

## C++ solution

```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
     int n = nums.size();
           vector<bool> flag(n+1, false);
           for(int i=0; i<n; i++){
            flag[nums[i]]= true;
        }
        for(int i=0; i<=n; i++){
            if(flag[i]==false) return i;
        }
        return 2;
    }
};
```
