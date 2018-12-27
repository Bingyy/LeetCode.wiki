
```c++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        int a = getRealValue(l1);
        int b = getRealValue(l2);
        int sum = a + b;
        ListNode* res = outputListNode(outputDigits(sum));
        return res;   
    }
    
    // 链表的反向读取 -- 用栈来存储
    int getRealValue(ListNode* l) {
        vector<int> stack;
        
        int res = 0;
        
        while(l != NULL) { 
            stack.push_back(l->val);
            l = l->next;
        }
        
        // 读取堆栈
        for(auto iter=stack.rbegin(); iter != stack.rend(); iter++) {
            res = 10 * res + *iter;
        }
        
        return res;
    }
    
    // 数字转为digits
    vector<int> outputDigits(int num) {
        vector<int> digits;
        if(num == 0) {
            digits.push_back(0);
        }
        
        while(num != 0) {
            int digit = num % 10;
            num /= 10;
            digits.push_back(digit);
        }
        return digits;
    }
    
    // 数组变单链表
    ListNode* outputListNode(vector<int> nums) {
        ListNode* head = new ListNode(0);
        ListNode* cur = head;
        for(auto iter = nums.begin(); iter != nums.end(); iter++) {
            ListNode* temp = new ListNode(*iter);
            cur->next = temp;
            cur = temp;
        }
        return head->next;
    }
    
};
```

这里用的是先把数字取出再打散成数字的方式，但是int和long long都有自己的表示范围，很容易超出，导致答案错误。