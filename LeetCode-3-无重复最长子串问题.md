### 问题描述

给定一个字符串，请你找出其中不含有重复字符的 最长子串 的长度。

示例 1:

输入: "abcabcbb"
输出: 3 
解释: 因为无重复字符的最长子串是 "abc"，所以其长度为 3。
示例 2:

输入: "bbbbb"
输出: 1
解释: 因为无重复字符的最长子串是 "b"，所以其长度为 1。
示例 3:

输入: "pwwkew"
输出: 3
解释: 因为无重复字符的最长子串是 "wke"，所以其长度为 3。
     请注意，你的答案必须是 子串 的长度，"pwke" 是一个子序列，不是子串。

### 解决思路

解决问题的思路是，**滑动窗口**。具体实现起来就是两个下标跟踪。

### 方法一

```C++
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        // 基于滑动窗口机制计算最长无重复子串
        // set用于过滤
        set<char> set;
        int maxLength = 0;
        for(int i = 0; i < s.size(); i++) {
            // set.insert(s[i]);
            for(int j = i; j < s.size(); j++) {
                if(!set.count(s[j])) {
                    set.insert(s[j]);
                    // 不是所有的用例都是有相同元素出现来触发截止，所以将判断拿到这里来
                    if(maxLength < set.size()) {
                        maxLength = set.size();
                    }
                } else { 
                    break;
                }
            }
            set.clear();  
        }
        
        return maxLength;
    }
};
```
在写代码时遇到的一个遗漏点是，我在判断最大长度时，用的是`set`的`size()`函数取出，不是用`i,j`这两个下标计算得出，计算的契机是遇到相同的元素时，但是给定一个字符串`ab`，最长无重复子串就是`ab`，没有重复的`a`或者`b`来触发，所以，判断需要写在`if`内而不是`else`里。

性能分析：$O(n^2)$.

END.