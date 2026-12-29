# 1. Two Sum

**Difficulty:** Easy  
**Category:** Arrays & Hashing  
**Topics:** Array, Hash Table  
**Problem:** https://leetcode.com/problems/two-sum/

| Solution | Runtime | Memory | Time | Space | Solved |
| --- | --- | --- | --- | --- | --- |
| [C++](./0001-two-sum.cpp) | 42 ms (beats 28.1%) | 14.2 MB (beats 65.8%) | - | - | 2026-12-29 |

## C++ solution

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        vector<int> ans(2);

        for(int i = 0; i < nums.size(); i++) {
            for(int j = i + 1; j < nums.size(); j++) {

                if(nums[i] + nums[j] == target) {
                    ans[0] = i;
                    ans[1] = j;
                    return ans;
                }
            }
        }

        return ans;
    }
};
```
