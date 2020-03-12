## Data Structure
```
outline
1. array和linkedlist的介绍以及对比
2. 基本题型以及操作
3. 栗子
```

### 1. 介绍及对比
#### 1. array
1. 存储方式：
  
     内存中连续存储
2. 特点：
 
     查找快(O(1)),插入删除慢(O(n))；因为查找只需要下标查找，而插入时，插入删除点之后的数据全部需要移位

3. deque：

     阉割版的linkedlist，可以从头尾进行操作，但是存储方式仍是连续的，本质上仍是array，可以理解为强化查找，弱化插入删除的链表
#### 2. linkedlist
1. 存储方式：

     内存中分散存储，存储内容包括value和下一个node的地址
2. java中的存储方式：
    
     java中一切变量全部以object方式存储，虽然一个linkedlist的node，本身数据占四个字节（假设为int型），next的地址占4个字节，但是node这个object本身也占四个字节，这四个字节存储了node本身这个object的地址，因此shallow copy时，即使直接将一个node赋值给另外一个node，只改变了这个被赋值的node object的存储地址，并不改变链表本身的顺序结构以及数据；若要通过node之间的赋值改变一个node的内容，需要deep copy（简单理解为：java中，一个node的value以及next，与node变量本身的地址分开存储，value与next存于heap之中，而node变量存于stack，node变量所存储的地址指向value所在的地址）
 
     请看下面这个例子，第二次输出的时候，对node1只进行了shallow copy，所以其实改变的只是将node1本身所在的地址改变为了node2，内存中value为1的数据结点仍然存在，head所指向的node仍然是值为1的数据结点，所以输出结果跟第一次一样，仍然是1->2->3->null;

     ![](https://s2.ax1x.com/2020/02/22/3KyXdI.png)
3. 如何改变链表的值？

     1. 改变链表的值：直接复制node.value即可
     2. 改变结构：链表的结构由每一个node单元的next决定，因为next里面存储了其下一个node结点的地址，于是只有改变node.next才可以改变链表结构，单纯的给node赋值，只会在stack里生成一个临时的变量，并且该变量会在函数结束后被销毁
### 2. 基本题型以及操作
#### 1. linkedlist
1. 题型：翻转，快慢指针找中点以及环，排序，归并
2. dummy node的使用：一般用于链表改变结构时，设dummy.next为head，如果需要返回head，最后返回dummy.next即可
#### 2. array
1. 题型：排序，subarray
2. prefix sum的使用：

     需要求subarray的sum时，使用brute force时间复杂度是n²，于是我们使用一种prefix sum的思路，使得时间复杂度降为n，prefix具体实现：

     1. 求任何一个subarray的sum，即从index为i的点一直加和到j的点，我们可以从推导得知：sum[i,j]= sum[0,j]-sum[0,i-1],即从0至j的和，减去从0至i-1的和
     2. 我们遍历array一次，即可分次获得到所有点的sum，记录这些sum，便可以获得所有可能子数组的sum
### 3. 栗子
#### 1. 链表的翻转 
#### leetcode 206. Reverse Linked List
1. 题目：给予一个链表，整个翻转，返回新的head
2. 思路： 经典的链表三步翻转：pre记录左侧点，cur记录其next，temp记录cur的next，翻转cur与pre的关系，pre更新为cur，cur更新为temp，pre从null开始，直至cur为null跳出
3. 代码：
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        if(head == null) return head;
        ListNode pre = null;
        ListNode cur = head;
        while(cur != null){
            ListNode temp = cur.next;
            cur.next = pre;
            pre = cur;
            cur = temp;
        }
        return pre;
    }
}
```
#### 92. Reverse Linked List II
1. 题目：给予一个链表head，以及int m&n（m<n），要求翻转第m个node到第n个node之间的链表（包含m及n），返回head
2. 思路：

     我们从head开始，先找到第m个点，随后开始翻转m到n之间的链表，但是需要注意，我们要额外记录第m个点之前的那个点，因为翻转结束后，我们需要将这个点的next置为第n个点（第n个点后面的点因为已经被cur记录，因此不需要额外记录）
 
     除此之外，本题我们需要使用dummy node，因为如果从head便开始翻转，我们无法记录head之前的那个null，而且使用dummy，最后直接返回dummy.next既是new head，非常方便
3. 代码
```java
class Solution {
    public ListNode reverseBetween(ListNode head, int m, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        int count = 1;
        ListNode cur = head.next;
        ListNode pre = head;
        ListNode first = dummy;
        while(count < n){
            if(count >= m){
                ListNode temp = cur.next;
                cur.next = pre;
                pre = cur;
                cur = temp;
                count++;
            }
            else{
                first = head;
                head = head.next;
                pre = head;
                cur = pre.next;
                count++;
            }
        }
        head.next = cur;
        first.next = pre;
        return dummy.next;
    }
}
```
#### 分批次翻转 leetcode25. Reverse Nodes in k-Group
https://leetcode.com/problems/reverse-nodes-in-k-group/

类似题型：leetcode 24. Swap Nodes in Pairs
1. 题目：给予一个链表，以及一个数字k，要求链表内从head开始，每k个点为一组进行翻转，如果最后不够k个点，则保留剩下的点不翻转
2. 思路：

      本题思路较为清楚，写一个while循环，每k个点进行内部翻转即可，不够k个点就跳出，注意每组点首尾两端的处理即可
3. 代码：
```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0, null);
        dummy.next = head;
        head = dummy;
        while(head != null){
            head = reverseK(head,k);
        }
        return dummy.next;
    }
    
    private ListNode reverseK(ListNode head, int k){
        int count = 0;
        ListNode check = head;
        while(check != null && check.next != null&& count<k){
            check = check.next;
            count++;
        }
        if(k!=count){
            return null;
        }
        count = 1;
        ListNode pre = head.next;
        ListNode start = pre;
        ListNode cur = pre.next;
        while(count < k){
            ListNode temp = cur.next;
            cur.next = pre;
            pre = cur;
            cur = temp;
            count++;
        }
        start.next = cur;
        head.next = pre;
        return start;
    }
}
```

      1. 本题第一个要点是每k个点翻转时，这k个点首尾两端的处理，我们需要根据上一题中的注意事项，额外记录前一个点，并在循环中每次返回这个点，作为下一个循环的开始
      2. 本题第二个要点是如果k大于链表的长度怎么办，我们可以推导，如果翻转长度k==链表长度l，则实际链表没有翻转则跟k=2（k%l）一样，我们也按照这个思路处理

      