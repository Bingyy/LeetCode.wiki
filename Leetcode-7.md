非AC版本，只是作为回顾：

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