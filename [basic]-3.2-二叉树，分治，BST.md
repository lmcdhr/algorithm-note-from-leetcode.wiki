### 复习题：力扣236，173，450
### 练习题：all done
### 未完成：一些例题的iteration方法（学完bfs后更新）
## 二叉树与分治
#### 1. 目录：
1. 要点：解题思路和注意事项
2. 例题：
     1. 利用分治的二叉树基础：力扣104，257，1120，236，
     2. 分治BST：98，110，
     3. BST基础操作（遍历，增，删，查，插，successor）：426，173，285，510，701，450
### 1. 要点
#### 1. 如何寻找解题思路：
1. 遇到binary tree，一般都可以用recursion的方法求解，而recursion需要分别递归左右子树，于是我们主要是需要找到左右child与问题中所求结果的联系
2. 一般的解法中，递归程序分为以下三部分：
     1. 递归出口：一般是if(node == null) return; 也可能是判断是否存在左右子树
     2. 分治：分别递归左右子树
     3. 具体操作：操作步骤的位置根据题型（所需要的遍历方式，一般是中序或者后序）的不同，写于不同位置，后序写在递归方程之后，中序则写在两个递归方程的中间
3. 考虑特殊情况：
     1. 一些情况下，递归出口不只是判断该节点是否为空，有时需要判断该店是否存在子结点（具体例子请看下面的题）
     2. 写完整体程序后，需要考虑整个树只要一个节点的情况，是否跑的通
#### 2. 特殊说明：
1. 不但要掌握recursion写法，大部分题也需要掌握iteration写法（面试考官：can you deal this question also with stack or queue？其实就是在问iteration写法）
2. 学会使用ResultType类：

    在做题时，有时我们会return -1来表示递归到的点不满足我们题目要求，这样写程序看起来简洁，但是真正面试的时候需要避免这种做法，因为这样会造成变量二义性，如果必须这样做，也需要定义一个常量，比如：static int NotBalanced = -1 ，随后return NotBalnced 而不是单纯的返回-1；

    真正面试和工作时，如果需要return多个值，尽量使用新定义的ResultType类，将结果存储于一个个Object中，这样程序比较满足实际工作中的需要，也不会损害时间复杂度（请看习题栗子）

### 2. 栗子
#### 1. 力扣104：Maximum Depth of Binary Tree
1. 题目：给予一个tree， 返回其最大depth
2. 思路：
    1. 分治：一个结点的最大深度是其左右子树中较大的depth再+1， 因此使用分治，而递归的跳出条件是当走到空节点（树的最底层），这时我们返回0，就可以完成bottom-up的递归过程
    2. 遍历：设置全局变量记录最大深度，设置root结点深度为0，使用前序遍历，每次在遍历子树之前，判断是否需要更新全局变量，与分治相反，是自上而下的遍历过程
3. 代码：
    1. 分治
```java
class Solution {
    public int maxDepth(TreeNode root) {
        
        if(root == null){
            return 0;
        }
        
        return Math.max(maxDepth(root.left), maxDepth(root.right))+1;
    }
}
```

    2. 遍历：

```java
public class Solution {

    private int depth;
    
    public int maxDepth(TreeNode root) {
        depth = 0;
        helper(root, 1);
        
        return depth;
    }
    
    private void helper(TreeNode node, int curtDepth) {
        if (node == null) {
            return;
        }
        
        if (curtDepth > depth) {
            depth = curtDepth;
        }
        
        helper(node.left, curtDepth + 1);
        helper(node.right, curtDepth + 1);
    }
}
```
#### 2. 力扣257: Binary Tree Paths
https://leetcode.com/problems/binary-tree-paths/
1. 题目：给予一个树，输出所有从根节点到叶结点的路径
2. 思路：
    
    不难想到从某点到其可以达到的所有叶结点的路径，等于其左右子节点所有path，加上该结点的值，符合分治的思想；具体做法：递归结束条件：达到为空的点；随后开始调用递归方程，分治左右子节点，随后的具体处理方法为：将得到的左右subpath利用for循环添加到总path中；最后检验特殊情况，发现只有一个结点时，无法正确输出结果（会带箭头->),于是我们增加一个新的跳出递归条件，及当达到叶结点时，返回一个只有叶结点val的path。
3. 代码：
```java
class Solution {
    public List<String> binaryTreePaths(TreeNode root) {
        List<String> result = helper(root);
        return result;
    }
    
    private List<String> helper(TreeNode node){
        
        List<String> path = new ArrayList<>();
        
        if(node == null){
            return path;
        }
        
        if(node.left == null && node.right == null){
            path.add(Integer.toString(node.val));
            return path;
        }

        List<String> left = helper(node.left);
        List<String> right = helper(node.right);
        
        for(String i: left){
            path.add(node.val + "->" + i);
        }
        
        for(String i:right){
            path.add(node.val + "->" + i);
        }
        
        return path;
    }
}
```
#### 3. 力扣1120. Maximum Average Subtree
https://leetcode.com/problems/maximum-average-subtree/
1. 题目：给予一颗二叉树，每个点的值>0且不重复，求一个结点，使以其为根的子树包含的所有节点平均值最大
2. 思路：
    
     本题想到分治思路并不难，然而求平均值需要知道左右子树的总和和结点数量，于是需要返回多个值而非单个值，这里我们可以返回一个array（或者pair），但是九章算法老师推荐我们新建一个ResultType类来记录多个值，这样更符合工作编程规范和实际。在该问题解决后，其他思路与之前题目类似
3. 代码：（可以继续优化，但复杂度相同）
```java
class ResultType{
    public int sum = 0;
    public int count = 0;
    public ResultType(int sum, int count){
        this.sum = sum;
        this.count = count;
    }
    public double get_avg(){
        if (this.count != 0)
            return (double)this.sum/this.count;
        else
            return 0;
    }
}

class Solution {
    public double res = 0;
    public double maximumAverageSubtree(TreeNode root) {
        ResultType last=helper(root);
        if (last.get_avg()>res)
            res=last.get_avg();
        return res;
    }
    
    public ResultType helper(TreeNode node){
        if(node == null)
            return new ResultType(0,0);
        
        ResultType left = helper(node.left);
        ResultType right = helper(node.right);
        
        if(left.get_avg() > res)
            res = left.get_avg();
        if(right.get_avg() > res)
            res = right.get_avg();
        
        return new ResultType(left.sum+right.sum+node.val, left.count+right.count+1);
        
    }
}
```

#### 4. 力扣236：Lowest Common Ancestor of a Binary Tree
https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/
1. 题目：给予一个二叉树，每个结点的值唯一，给予两个结点（确认包含这两个点），求他们的最lowest共同ancestor（他们都是这个ancestor的child，且这个共同祖先是距离根节点最远的那个）
2. 思路：

     本题可以用bfs遍历出每一个点的parent点，但是用分治可以更为巧妙地解出，不需要借助额外的空间。我们分开左右子树分别查找这两个点，每当找到其中一个点时，便return这个点，此时无非以下几种情况：
     1. 两个点同在一棵子树上
     2. 两个点分别在两个子树上
     3. 目前无法找到这两个点

     现在我们分类讨论：
     1. 两个点在同一棵子树上，则递归回到root时，所返回的left或right的值至少有一个是null（如果题目中告诉我们这两个点可能是树之外的点，则需要额外讨论），返回的点即为这两个点中较为靠近root点的那个，而这种情况下，说明一个点是另一个点的parent点，于是我们的答案便是这个parent点，我们只需直接返回得到的这个点即可
     2. 两个点分别在两个子树，那么递归回到他们的公共祖先时，left和right的值都不为空，我们返回这个公共祖先即可
     3. 目前还无法找到（left和right都为null），返回null，继续网上递归
     
     这就是本题写在递归函数后面的具体方法，随后我们检查特殊情况，主要有：
     1. 空树：递归退出条件便是空树的情况，满足
     2. 根节点便是其中一个点：直接返回root（因为题目已经告诉我们必能找到两个点，如果没有这个前提，需要继续讨论）
    
     在解法中，我还利用了一个全局变量res来加快进程，省略了一些没必要的过程，在上述第二种情况（left和right都不为空）时，我们可以用res记录这个点，并在递归退出条件中加上：如果res有值，则返回null直接退出递归，这样可以在两个点分别在两个子树（两个点互不为对方的parent）情况下，省略找到公共祖先后不必要的递归

     为什么其他情况（其中一个点是另一个点的parent）不能省略？因为这种情况下我们只有递归回root点，才能确定一个点是另一个的parent，而不是我们还没reach这个点（不懂的话可以画个图试一下）
3. 代码：
```java
class Solution {
    TreeNode res = null;
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if(res != null)
            return null;
        if(root==null || root==p || root==q){
            return root;
        }
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        
        if(left!=null && right!=null)
        {
            res=root;
            return root;           
        }
        if(left!=null)
            return left;
        if(right!=null)
            return right;
        return null;
        
    }
}
```
#### 5. 力扣98：Validate Binary Search Tree
https://leetcode.com/problems/validate-binary-search-tree/ 

类似题型：力扣 110.balanced binary tree
https://leetcode.com/problems/balanced-binary-tree/submissions/
1. 题目：给予一个二叉树，判断是否为BST
2. 思路：
     
      根据二叉树的定义：根节点比左子树所有点大，比右子树所有点小，不难想到分治，而且需要返回两个值：该点所构成子树的最大值max，和该点构成的子树是否为BST的bool值isbalanced，判断语句不难写，并向上递归给其parent点。不过需要一些特殊情况的考虑：
      1. 空树：递归的返回条件
      2. 某点的left或right child为空：
           
          左边为空，则min返回该点的val，右边为空，则max返回该点的val
3. 代码：
```java
class ResultType{
    public TreeNode max;
    public TreeNode min;
    public boolean isvalid;
    public ResultType(boolean isvalid){
        this.max = null;
        this.min = null;
        this.isvalid = isvalid;
    }
}

class Solution {
    public boolean isValidBST(TreeNode root) {
        return helper(root).isvalid;
    }
    
    public ResultType helper(TreeNode root){
        if(root == null)
            return new ResultType(true);
        
        ResultType left = helper(root.left);
        ResultType right = helper(root.right);
        
        if(left.isvalid == false || right.isvalid == false) 
            return new ResultType(false);
        if (left.max != null && left.max.val >= root.val) 
            return new ResultType(false); 
        if (right.min != null && right.min.val <= root.val)
            return new ResultType(false);
        
        ResultType result = new ResultType(true);
        if(right.max == null)
            result.max = root;
        else
            result.max = right.max;
        if(left.min == null)
            result.min = root;
        else
            result.min = left.min;
        return result;

    }
}
```
#### 6. 426. Convert Binary Search Tree to Sorted Doubly Linked List
1. 题目：给予一个BST，将其转化为一个升序链表
2. 思路：
     
     BST的正序遍历本身就是一个升序数列，直接正序遍历后存入双向链表即可，不过最后要注意处理最后一个点和第一个点的连接，于是我们使用一个全局变量来记录第一个和最后一个点，以便于最后的连接
3. 代码：
```java
class Solution {
    private Node first;
    private Node last;
    
    public Node treeToDoublyList(Node root) {
        if(root == null)
            return null;
        helper(root);
        last.right = first;
        first.left = last;
        return first;
    }
    
    public void helper(Node node){
        if(node != null){
            helper(node.left);
            if(last == null){
                first = node;
            }
            else{
                last.right = node;
                node.left = last;
            }
            last = node;
            helper(node.right);
        }
    }
};
```
#### 7. 力扣173. Binary Search Tree Iterator
https://leetcode.com/problems/binary-search-tree-iterator/
1. 题目： 给予一个BST类，写出两个函数next和havenext，next返回下一个最小的值（一次返回一个），havenext返回是否还有下一个值可供输出
2. 思路：
       
      1. 思路1：遍历一遍BST，将结果记录进list或链表中，设置全局变量记录index，一次输出一个，index++，根据index和array.size判断是否还有下一个值可以输出。缺点：需要额外空间记录bst，空间复杂度n

      2. 思路2：利用stack：
            1. 在构造函数中，从root一路遍历到最左侧子节点（leftmost函数），这是从root到最小点（第一个输出的点）的路径，分别压入栈
            2. 每次执行next：输出栈顶函数，并判断该点是否有右子节点，如果有，将右子节点作为参数传入leftmost函数（解释：当我们遍历到一个点时，按照BST结点的属性及大小关系（题目要求从小到大输出），我们的输出顺序应该是：结点的左子节点->结点自己->结点右子节点->结点的parent，因此当我们输出完一个结点自己后，应该先判断他的右子节点是否存在，而且判断他右子节点是否存在子树，这些结点的数值都比该结点的parent点小，需要提前输出）
            3. 根据目前栈是否为空判断是否有next
3. 代码：（仅给出第二种思路，第一种思路不会写请去吃蝙蝠刺身自行了断）
```java
class BSTIterator {
    
    Stack<TreeNode> stack;
    public BSTIterator(TreeNode root) {
        this.stack = new Stack<TreeNode>();
        this.get_left(root);
    }

    private void get_left(TreeNode node){
        while(node != null){
            this.stack.push(node);
            node = node.left;
        }
    }

    /** @return the next smallest number */
    public int next() {
        TreeNode temp = this.stack.pop();
        if(temp.right != null){
            this.get_left(temp.right);
        }
        return temp.val;
    }
    
    /** @return whether we have a next smallest number */
    public boolean hasNext() {
        return !this.stack.isEmpty();
    }
}

```
#### 8.力扣285&510. find successor
https://leetcode.com/problems/inorder-successor-in-bst/

https://leetcode.com/problems/inorder-successor-in-bst-ii/
1. 题目：
都是在BST中查找一个node的successor，285是给予root点和每个点的左右子结点，510是不给予root点，但给予每个点的左右子节点和parent结点
2. 思路：

     1. 给予root，则从root开始遍历，如果val>node.val,则记录这一点，并去左子树，如果<=，则去右子树，直到遍历到null返回，记录的点即为答案
     2. 不给予root，但是给予parent，则答案很明了；1.该点右子树的最左子节点，2.如果没有右子树，则是parent点
3. 代码：略~ #doge

#### 9.力扣701. Insert into a Binary Search Tree
https://leetcode.com/problems/insert-into-a-binary-search-tree/
1. 题目：给予一个BST，一个值val，将该值插入树中，使得新树仍为BST
2. 思路：

      本题重点是掌握这种递归层层返回的写法
      1. iteration写法，node.val>val,去左子节点，否则去右子节点，直到node为null，生成新结点，插入该位置
      2. recursion写法：跳出条件：节点为空，直接生成新节点；如果val>=node.val，则递归生成node的右子节点，将node.right作为参数传入递归，< node.val时亦然，最后返回root
3. 代码：递归版本
```java
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        if(root == null)
            return new TreeNode(val);
        
        if(val >= root.val){
            root.right = insertIntoBST(root.right, val);
        }
        else{
            root.left = insertIntoBST(root.left, val);
        }
        
        return root;
    }
    
}
```
#### 10. 力扣450. Delete Node in a BST
1. 题目：给予一个BST，和一个值key，找到值为key的点，如果找到了，删除这个点，生成一个新的BST，返回root
2. 思路：
     
      树的题，无非是根据一定限制条件遍历，在本题遍历过程中，无非有以下五种情况：
      1. key值不等于node.val && key< node.val: 递归返回一个新的重新遍历的左子树，将左子树当做参数传入函数中
      2. key值不等于node.val && key> node.val: 递归返回一个新的右子树
      3. key = node.val && node左右结点都为空：直接删除该结点
      4. key = node.val && node左右有一个结点为空：用node的唯一子节点替代node，并删除node
      5. key = node.val && node左右子节点都不为空：
            1. 找successor（右子树最左节点）并记录successor的parent点（之后根据parent点是否就是node，替换结点时有不同操作）
            2. 将node替换为successor（如果parent点不是node，还需要额外两步，具体见代码）
            3. 返回successor，结束递归
      时间复杂度：从根节点到key值结点的succes，一次向下走一层，因此是log（h），h为key值结点的successor的高度
3. 代码：
```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if(root == null){
            return null;
        }
        if(root.val > key){
            root.left = this.deleteNode(root.left, key);
        }
        else if(root.val < key){
            root.right = this.deleteNode(root.right, key);
        }
        else{
            TreeNode new_root = null;
            if(root.left == null){
                new_root = root.right;
            }
            else if(root.right == null){
                new_root = root.left;
            }
            else{
                TreeNode parent = root;
                new_root = root.right;
                while(new_root.left != null){
                    parent = new_root;
                    new_root = new_root.left;
                }
                
                if(parent != root){
                    parent.left = new_root.right;
                    new_root.right = root.right;
                }
                new_root.left = root.left;
            }
            root.left = null;
            root.right = null;    
            return new_root;
        }
        return root;
    }
}
```