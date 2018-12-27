### 题目描述

给出一个 32 位的有符号整数，你需要将这个整数中每位上的数字进行反转。

示例 1:

输入: 123
输出: 321
 示例 2:

输入: -123
输出: -321
示例 3:

输入: 120
输出: 21
注意:

假设我们的环境只能存储得下 32 位的有符号整数，则其数值范围为 [−231,  231 − 1]。请根据这个假设，如果反转后整数溢出那么就返回 0。

最大最小值分别为：
2147483647 -2147483648

**非AC版本，只是作为回顾**：

```C++
class Solution {
public:
    int reverse(int x) {
        int flag = 0; // 0,1,2...
        if(x < 0) { // -1,-2,...
            flag = 1;
        }
        vector<int> digits = toDigits(abs(x));
        int res = toRealNumber(digits);
        
        if (res > INT_MAX || res < INT_MIN) {
            return 0;
        }
        if(flag) {
            return -res;
        } else {
            return res;
        }
    }
    
    // 转成digits数组
    vector<int> toDigits(int x) {
        // x >= 0
        vector<int> digits;
        while(x != 0) {
            int digit = x % 10;
            x /= 10;
            digits.push_back(digit);
        }
        return digits;
    }
    
    // 数组变为真实数值
    int toRealNumber(vector<int> digits) {
        int res = 0;
        for(auto iter = digits.begin(); iter != digits.end(); iter++) {
            if (res > INT_MAX / 10 || res == INT_MAX / 10 && *iter > 7) {
                return 0;
            }
            res = 10 * res + *iter;
        }
        return res;
    }
};
```

### AC解法

```C++
class Solution {
public:
    int reverse(int x) {
        int res = 0;
        // 这里不用特别区分正负
        while(x != 0) {
            int digit = x % 10;
            x /= 10;
            // 处理溢出
            if(res > INT_MAX / 10 || res == INT_MAX / 10 && digit > 7) return 0;
            if(res < INT_MIN / 10 || res == INT_MIN / 10 && digit <-8) return 0;
            res = res * 10 + digit;
        }
        return res;
    }
};

```