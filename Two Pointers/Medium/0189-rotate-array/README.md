# 189. Rotate Array

**Difficulty:** Medium  
**Category:** Two Pointers  
**Topics:** Array, Math, Two Pointers  
**Problem:** https://leetcode.com/problems/rotate-array/

| Solution | Runtime | Memory | Time | Space | Solved |
| --- | --- | --- | --- | --- | --- |
| [C++](./0189-rotate-array.cpp) | 0 ms (beats 100%) | 263.4 MB (beats 46%) | - | - | 2026-08-24 |

## C++ solution

```cpp
class Solution {
public:
    void reverse(vector<int>& arr, int i, int j){
        while(i<j){
            swap(arr[i],arr[j]);
            i++;
            j--;
        }
    }
    void rotate(vector<int>& arr, int k) {
        int n = arr.size();
        k = k % n;
        reverse(arr,0,n-1);
        reverse(arr,0,k-1);
        reverse(arr,k,n-1);
    }
};
```
