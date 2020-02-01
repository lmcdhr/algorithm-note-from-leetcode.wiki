### 未完成：后序遍历的迭代写法，莫里斯迭代法 
## 1. traversal of trees 树的遍历
### 1. 遍历方式：
#### 1. 按遍历顺序：
1. 前序遍历：根->左->右
2. 中序遍历：左->根->右，BST中，根节点大于左节点小于右结点，所以中序遍历常作为获得BST升序数列的方法之一
3. 后序遍历：左->右->根，先处理子节点，再返回处理根节点，常用于binary tree向上递归相关题型中
#### 2. 按遍历方法：
1. 递归法：
2. 迭代法：（以前序）
    1. 基本思路：
      * 1. 建立队列q（队列的性质先进先出），建立temp指向root，从root开始，初始化参数size为0，将root入栈
      * 2. 跳出条件：q的size为0：
        * 1. 获取q的size，for循环执行q.size()次：取出栈顶元素，将其左子节点，右子节点入栈，将栈顶元素的值输入进一个vector
        * 2. 将每次获取的vector合并为一个二维vector，得到相应结果
    2. 代码：
```C++
class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        if(root==NULL)
            return {};
        vector<vector<int>> res;
        queue<TreeNode*> q;
        vector<int> e;
        int size=0;
        q.push(root);
        while(!q.empty())
        {
            e.clear();
            size=q.size();
            for(int i=0;i<size;i++)
            {
                TreeNode* temp=q.front();           
                q.pop();
                e.push_back(temp->val);
                if(temp->left)
                    q.push(temp->left);
                if(temp->right)
                    q.push(temp->right);
            }
            res.push_back(e);   
        }
        return res;
    }
};
```
### 2. 遍历思路：
#### 1. iteration：时间n，空间n
1. 基础思路：（前序为例）
  * 1. 建立空stack，建立temp指向root，从root开始
  * 2. 跳出条件：temp为空且stack为空
    * 1. 如果temp不为空，则将temp结点入栈并输出，用temp的左子节点更新temp
    * 2. 如果temp为空，则取出stack栈顶元素（栈顶存储的结点）node（temp的父节点），temp更新为node的右子节点
  * 3. 重复2循环，直至跳出
2. 代码：
```C++
class Solution {
public:
    vector<int> preorderTraversal(TreeNode* root) {
        vector<int>res;
        stack<TreeNode*> s;
        TreeNode* temp=root;
        while(temp!=NULL||!s.empty())
        {
            if(temp!=NULL)
            {
                res.push_back(temp->val);
                s.push(temp);
                temp=temp->left;
            }
            else
            {
                TreeNode* n=s.top();
                s.pop();
                temp=n->right;
            }
        }
        return res;
    }
};
```
#### 2. recursion：时间n，空间n
1. 基础思路：（前序为例）
  * 1. 从root开始
  * 2. 执行递归，先输出，再左，再右
2. 代码：
```c++
class Solution {
public:
    vector<int> preorderTraversal(TreeNode* root)
    {
        vector<int> value;
        pre(root,value);
        return value;
    }
    void pre(TreeNode* root,vector<int>& value) {
        if(root==NULL)
            return;
        value.push_back(root->val);
        pre(root->left,value);
        pre(root->right,value);
    }
};
```
#### 3. morris：时间n，空间1
1. 基础思路：
  * 利用树结点的predessor
  * 1. 从root开始，设置cur结点，初始值为root
  * 2. 当cur左子节点为空：输出当前结点，以cur的右子节点作为cur
  * 3. 当cur左子节点不为空时，找到cur结点的predecessor
    * 1. 如果pre的右子节点为空，则将pre的右子节点设为cur，cur更新为cur的左子节点(个人理解：因为一个遍历小循环的结束是遍历到一个cur结点的pre结点，结束时因为没有stack作为辅助，所以无法找到需要返回的父节点（cur），而将pre右子结点设为cur，便可以通过第二步小循环结束时返回右子结点，准确的知道应该返回的父节点)妙啊弟弟！
    * 2. 如果pre的右子节点为cur（说明小循环结束），则将pre的右子节点设为NULL（恢复树的形状），输出当前val值，并将cur更新为cur的右子节点
  * 4. 重复上述2,3直到cur为空，跳出循环
2. 一些解读：
  * 1. morris算法的过程可以概括为：给每一个结点（其实是买一个子树的右结点）找到遍历完成后应该返回的父节点，然后根据遍历方式的不同在不同步骤进行输出
  * 2. 前序，中序遍历代码只是输出的位置不同，后续遍历需要大改
3. 代码：前序遍历
```C++
class Solution {
public:
    vector<int> preorderTraversal(TreeNode* root) {
        vector<int> res;
        TreeNode* cur=root;
        TreeNode* pre=NULL;
        while(cur!=NULL)
        {
            if(cur->left==NULL)
            {
                res.push_back(cur->val);
                cur=cur->right;
            }
            else
            {
                pre=cur->left;
                while(pre->right!=NULL&&pre->right!=cur)
                    pre=pre->right;
                if(pre->right==NULL)
                {
                    pre->right=cur;
                    res.push_back(cur->val);
                    cur=cur->left;
                }
                else
                {
                    pre->right=NULL;
                    cur=cur->right;
                }
            }
        }
        return res;
    }
};
```