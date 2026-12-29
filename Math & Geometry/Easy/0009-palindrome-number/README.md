# 9. Palindrome Number

**Difficulty:** Easy  
**Category:** Math & Geometry  
**Topics:** Math  
**Problem:** https://leetcode.com/problems/palindrome-number/

| Solution | Runtime | Memory | Time | Space | Solved |
| --- | --- | --- | --- | --- | --- |
| [C++](./0009-palindrome-number.cpp) | 7 ms (beats 60.6%) | 8.7 MB (beats 34.1%) | - | - | 2026-12-29 |

## C++ solution

```cpp
class Solution {
public:
    bool isPalindrome(int x) {
        if(x < 0) return false;

        long long rev = 0;
        int original = x;

        while(x > 0) {
            rev = rev * 10 + x % 10;
            x /= 10;
        }

        return original == rev;
    }
};
```
