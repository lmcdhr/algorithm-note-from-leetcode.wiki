### 0. 相关题目
1. 前向指针题目(栗子1-4)：3，209，76，159（340，904），
2. 需要再复习：76，142
3. 快慢指针类(栗子5，6)：876，142（141）
4. 还没做：
### 1.基本概念
1. 双指针遍历数列，链表等，且数列有一定限制条件：如求最短或者求非重复，而且需要思考清楚，第二个指针是否可以单向遍历，是否会漏情况
2. 复杂度：双指针只单向遍历数据一次，因此从两个for循环的O(n²)简化为O(n),实际为2n
3. 重点：判断第二指针是否可以仅单向遍历而非从头遍历
### 2. 基本结构：
```C++
#双指针
int i=0;
int j=0;
#结构上依旧是for+while，但是因为j指针只向前而非从头遍历，因此算法整体复杂度被优化
for(i=0;i<n(数据长度);i++)
   while(j<n)
   {
      if(条件)
         j++;
         更新相关状态;
      else
         break;
   }
```
### 3. 写在栗子之前的小提普斯：
1. 在记录数量有限，不需要排序且个数一定的数据（比如159题中记录字母个数），使用数组比hash（unordered_map）更快速，因为哈希存在碰撞检测等机制，即使理论上而言，时间复杂度都是O（1）
2. 使用256长数组记录英文字母，因为asc2码是7位（2^7=256）
3. 理解142题中环开始点的推导过程
### 4. 栗子：
#### 1. leetcode209：Minimum Size Subarray Sum
1. 题目：给予一个array及一个target（int），求array中一个长度最小的连续最小子数列，使得该子数列的和大于等于target，并返回该子数列的长度，如果没有，则返回0：
```
Input: s = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: the subarray [4,3] has the minimal length under the problem constraint.
```
2. 思路：
1. 使用双指针，形成一个窗口；i指针从头至尾遍历整个array，j指针只遍历i指针右侧的数据，如果求得sum>=target,则记录一次长度n并减去第一个数据，直至i指针遍历完整个array
2. 解析：思路可以理解为求数列中以每一个数据为开头且求和大于等于target的子数列的长度，每当得到一个满足条件的子数列，如若将j指针左移，则求和不满足条件，如若将j指针右移，则长度不是最优；而且即使i++，j指针从当前位置继续向下查找即可，因为其左侧的子数列已经在之前的i值遍历时查找过，所以j指针可以仅进行单向遍历。随后在得到某一个满足条件的子数列后，记录长度，将第一个元素（array[i]）扣掉，即可开始下一次的遍历。因此整个算法其实就是i和j指针分别遍历array一次，复杂度O（n）+O（n），除定义变量外没有使用任何其他数据结构及存储空间，空间复杂度O（1）
3. 代码：
```C++
class Solution {
public:
    int minSubArrayLen(int s, vector<int>& nums) {
        int i=0;#左指针
        int j=0;#右指针
        int sum=0;#记录子数列的和
        int ans=INT_MAX;#记录长度
        for(i=0;i<nums.size();i++)#左指针遍历
        {
            while(j<nums.size()&&sum<s)#条件是求和小于s
            {
                sum+=nums[j];
                j++;
            }
            此时求得了一个和>s的子数列，通过长度判断是否记录该长度
            if(sum>=s)
            {
                ans=ans<(j-i)?ans:j-i;
            }
            左指针所在元素的子数列遍历完毕，删去该元素并开始下一次遍历
            sum-=nums[i];   
        }
        #输出结果
        if(ans!=INT_MAX)
            return ans;
        else
            return 0;
    }
};
```
#### 2. leetcode3: Longest Substring Without Repeating Characters
1. 题目：给予一个string，求一个最长且不包含重复char的子string，返回该子string长度
2. 思路：建立双指针i，j和哈希表check。i指针遍历整个string，j指针单向向右遍历:j指针找到一个满足条件的子数列时，在当前i值的更优解只会在i的右侧；而且即使i++，新的子数列仍然满足条件，因为j指针满足单项遍历的条件。判断j指针所在的字符是否在字典中出现过（是否在子string中出现过），如果没有将j指针所在的字符存入字典，值为1，如果出现过，则证明已找到该子string的末尾，判断是否记录新的长度，随后扣掉i指向的元素，i++继续查找，直至末尾
3. 代码：
```C++
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        if(s.length()<=1)
            return s.length();
        int i=0;
        int j=0;
        int ans=1;
        map<char,int> check;
        for(i=0;i<s.length();i++)
        {
            # 条件：未到末尾且没有重复
            while(j<s.length()&&check[s[j]]==0)
            {
                check[s[j]]=1;
                ans=ans<(j-i+1)?j-i+1:ans;                
                j++;   
            }
            #发现重复，i右移，开始下一次遍历
            check[s[i]]=0;  
        }
        return ans;    
    }
};
```
#### 3. leetcode76：Minimum Window Substring
1. 题目：
2. 思路：
3. 代码：
```C++
class Solution {
public:
    string minWindow(string s, string t) {
        unordered_map<char, int>m;
        int i = 0, j = 0, count = 0, minLen = INT_MAX;
        string res = "";
        for(auto x: t) m[x]++, count++;
        while(j < s.size()){
            if(m[s[j++]]-- > 0) count--;
            if(count == 0){
                while(m[s[i]] < 0) m[s[i++]]++;
                int len = j - i;
                if(len < minLen){
                    minLen = len;
                    res = s.substr(i, len);
                }
                m[s[i++]]++;
                count++;
            }
        }
        return res;
    }
};
```
#### 4. leetcode159:Longest Substring with At Most Two Distinct Characters
1. 题目：
给予一个string，找出一个最多包含2个不同字符的子string的长度
```
Input: "eceba"
Output: 3
Explanation: t is "ece" which its length is 3.
```
2. 思路：
与之前题目相同，双指针遍历，hash记录
3. 代码：
```C++
class Solution {
public:
    int lengthOfLongestSubstringTwoDistinct(string s) {
        if(s.empty()) return 0;
        int dict[256]; 
        fill_n(dict,256,0);
        int start = 0, len = 1, count = 0;
        for(int i=0; i<s.length(); i++) {
            dict[s[i]]++;
            if(dict[s[i]] == 1) 
            { 
                count++;
                while(count > 2) 
                {
                    dict[s[start]]--;
                    if(dict[s[start]] == 0) count--; 
                    start++;
                }
            }
            if(i-start+1 > len) len = i-start+1;
        }
        return len;
    }
};
```
#### 5. leetcode876：middle of the linked list
1. 题目：给予一个链表，找到最中间元素的值，如果有两个中间元素（链表长度为偶），返回第二个元素的值
2. 思路：使用快慢指针，一个一次移动一个元素，一个一次移动两个元素，这样当快指针到表尾（当前元素为空或者下个元素为空，当前元素为空说明链表长度为奇或者为空，下个为空说明长度为偶），慢指针正好到链表中值（恰好满足题目中的中值条件，无论就）
3. 代码：
```C++
class Solution {
public:
    ListNode* middleNode(ListNode* head) {
        ListNode *slow = head, *fast = head;
        while (fast && fast->next)
            slow = slow->next, fast = fast->next->next;
        return slow;
    }
};
```
#### 6. leetcode142: linked list cycle 2
1. 题目：给予一个链表，先判断其是否存在环（141），如果有，则找到环的起始元素位置（环的入口），没有则返回null
2. 思路：
    1. 找环：定义快慢指针，慢指针一次移动一个元素，快指针两个，如果有环，则两者必定相遇，否则快指针会到达链表的末尾
    2. 找起始位置推导过程：
       ```
       1. 现在已知有环，通过1可以找到快慢指针相遇的位置，设链表head距离环入口距离为x，相遇位置距离环入口距离为y，环的长度为r，再快慢指针相遇之前，快指针已绕环n圈（n>=1，必已经绕环1圈以上）
       2. 根据快指针速度是慢指针的二倍，可知其移动距离也是二倍，且相遇时，快指针比慢指针多走的距离是其绕环n圈的距离，得：s+nr=2s
       3. 慢指针走过的距离，是从链表head到入口，加上入口到相遇点的距离，得：s=x+y
       4. 带入，得到：nr=x+y，或：x=nr-y，x为head距离环入口位置，即题中所求的入口位置
       5. 我们通过1得到了相遇的位置坐标，记为counter，所以现在令指针p1从head开始，指针p2从counter开始，两者每次都走一格，于是当两者都走过了x距离时，我们可得：
             1. p1从链表head走了x，正好走到环入口位置
             2. p2从counter开始走，距离环入口距离为y，现在也走了x，也就是走了x=nr-y（通过之前的推导得知），nr为绕环n圈，随后-y，也就是相当于p2从距离环入口y的位置，先绕环n圈，还是在距离环入口y的位置，随后-y，到达环入口。
       6. 因此我们可知，两者第一次相遇时，必定是恰好走到了环的入口，由此得到环入口的坐标
       ```
3. 代码：
```C++
class Solution {
public:
    ListNode *detectCycle(ListNode *head) 
    {
        ListNode *fast=head, *slow=head;
        while(fast&&fast->next)
        {
            fast=fast->next->next;
            slow=slow->next;
            if(fast==slow)
            {
                return findpos(head,slow);
            }
        }
        return NULL;
    }
    
    ListNode *findpos(ListNode *head,ListNode* counter)
    {
        ListNode* slow=head;
        ListNode* fast=counter;
        while(slow!=fast)
        {
            fast=fast->next;
            slow=slow->next;
        }
        return slow;
    }
};
```