### 问题描述

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

Example:

Input: (2 -> 4 -> 3) + (5 -> 6 -> 4)
Output: 7 -> 0 -> 8
Explanation: 342 + 465 = 807.

### 解决思路

这个问题的总体思路是通过遍历单链表来模拟加法的过程，自己处理进位，且问题中将数字倒过来存放，其实降低了处理难度。但是也要注意一些细节，比如，手工处理加法时，需要对齐数据，然后较长的那个的剩余部分和0相加，所以我们用判断是否为空来设定当前位的值。

```C++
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
        ListNode *head = new ListNode(0);
        ListNode *cur = head;
        // ListNode *p = l1, *q = l2;
        int carry = 0;
        // 自己处理进位
        while(l1 || l2) {
            // 如果一个为空了，就设置为0，这样无需再写两个循环
            int x = l1 ? l1->val : 0;
            int y = l2 ? l2->val : 0;
            
            int sum = carry + x + y;
            
            carry = sum / 10;
            cur->next = new ListNode(sum % 10);
            cur = cur->next;
            
            if(l1) {
                l1 = l1->next;
            } 
            
            if(l2) {
                l2 = l2->next;
            } 
            
        }
        
        if(carry > 0) {
            // 处理最后的进位
            cur->next = new ListNode(carry);
        }
        return head->next;
    }
    
};

```

END.
