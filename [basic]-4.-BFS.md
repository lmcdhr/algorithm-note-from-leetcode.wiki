## BFS 
### outline:
#### 1. 应用场景
#### 2. 要点
#### 3. 例题
1. 树类：
2. (图)拓扑类：大公司OA必考题！
3. 图(棋盘)类：

### 1. 应用场景
#### 1. 图的遍历：
1. 二叉树的层级遍历（level order traversal）：层级遍历，树的序列化与反序列化，树的性质
2. 拓扑排序（topological sorting）（有向无环图）
3. 连接面问题（connected component）
#### 2. 图的最短路径

### 2. 要点
#### 1. 对比dfs：
1. bfs是对图的每一层进行遍历，而dfs是对某一点开始，从头至尾进行遍历，一个是横向，一个是竖向
2. bfs主要强调层与层之间的联系，如果题目是：获取所有可能的拓扑排序，那么则需要dfs
#### 2. 基本思路：
1. 首先，我们需要准备基本元素，例如在树中，获得root结点，以及左右结点（保证树可以遍历），图中则要获取所有结点，以及结点的neighbors（一般使用hashmap实现），拓扑还需要每一个点的入度indegree（使用arraylist实现即可）；拓扑排序需要保证图是有向无环图。
2. 随后开始遍历过程，一般是准备一个queue（java中用linkedlist实现，一般不可以用stack，原因了然），一次从queue中poll一个元素进行操作，queue中按照层级的顺序（bfs核心思想）会存储接下来要操作的点（所以例题中可以看到我一般将其命名为todo），一般是在上一层处理完后，将下一层的点放入该queue中（树是利用父子结点关系判断，拓扑中是利用入度，图中一般是通过上下左右关系）
3. 跳出遍历的条件一般是queue不为空，当然，结合题意可以加入其它限制条件
4. bfs实现的核心问题（非官方说法，自己的感觉）是如何筛选置入queue中的元素，否则在遍历树时，很容易走到null pointer，这一问题在树的序列化一题中尤为明显。
5. 如果需要分层输出或存储，则需要加入一次额外的for循环，循环次数是queue.size()；因为在这个for循环之后，我们每次处理完一层后，都会将下一层的所有数据存入queue并poll完上一层数据
#### 3. 时间复杂度和空间复杂度
1. 时间：整个bfs遍历所有点一次，一般为O(n)
2. 空间：一般情况下会存储所有点，或者边（点与点之间的关系），一般为O(n)
### 3. 例题
#### 1. 二叉树层级遍历类：力扣103（类似题目：102，107）
https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/
1. 题目：给予一个二叉树，按照zigzag（一层从左往右，下一层从右往左）顺序输出每一层树
2. 思路：

      二叉树按层来遍历，直接想到bfs，接下来想到如何解决zigzag输出的问题，这里我的思路是利用arraylist中add函数，将元素插入队列头，或者尾，从而满足从右往左或者从左往右输出；同时设置一个标识为1，每当输出完一层，乘以-1，从而实现1和-1的不停转换，从而得出这一层我们应该以何种顺序输出，其他写法和bfs基本写法一样
3. 小提普斯：

      二叉树的层级遍历有很多种顺序，例如从叶结点往根节点，或者左右顺序变换输出，这时只需要在将结果写入result array时，放入不同的位置即可。例如力扣107，要求用叶结点往根节点遍历，我们只需要将遍历的每一层放入最后总array的队头，而不是队尾即可
4. 代码：
```java
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        
        List<List<Integer>> res = new ArrayList<List<Integer>>();
        if(root == null){
            return res;
        }
        Queue<TreeNode> todo = new LinkedList<TreeNode>();
        int if_reverse = 1;
        todo.add(root);
        
        while(!todo.isEmpty()){
            int size = todo.size();
            List<Integer> layer = new ArrayList<Integer>();
            for(int i=0; i<size; i++){
                TreeNode node = todo.poll();
                if(if_reverse == 1){
                    layer.add(node.val);
                }
                else{
                    layer.add(0,node.val);
                }
                if(node.left != null){
                    todo.add(node.left);
                }
                if(node.right != null){
                    todo.add(node.right);
                }
            }
            if_reverse *= -1;
            res.add(layer);
        }
        return res;
    }
}
```

#### 2. 二叉树序列化与逆序列化：力扣297
https://leetcode.com/problems/serialize-and-deserialize-binary-tree/
1. 题目：给予一个二叉树，要求将树转化为一个list，随后再给予一个list，转化为一颗二叉树（具体要求请看网页）
2. 什么是序列化：
      1. 我们的数据结构都是保存在内存中，但是在存储时，我们需要将数据转化为字符串保存在硬盘中；计算机交互时，我们需要将数据转换为一系列的字符串数据才能进行传输，这一转换过程便是序列化
      2. 应用场景：数据的存储和传输
      3. 两大基本要求：压缩率，可读性
      4. 应用：xml，json，
      5. 例子：一个链表linkedlist[1,2,4,5]，转化为string：“1->2->4->5”
3. 思路：
      1. 序列化：简单的bfs，如果点不为空，写入val，为空则写入null，并将其左右子节点分别置入queue，但是需要注意的是，如果一个点的左右子结点有为空的情况，则不能将为空的子节点置入queue，否则会在下一次读取时读取null pointer，因此在置入左右结点之前，需要判断其是否为空
      2. 逆序列化：
 
            1. 思路与序列化思路相通，需要一个额外的pointer来记录我们在string中所处的位置（在树中我们有左右child来操作，但是string中没有，因此我们使用pointer实际是在模拟并获取树的左右子节点），queue中poll完一个元素后，我们进行两次处理，分别得出他的左右子树，随后分别pointer++，pointer便指向了queue中下一个点对应的左右子结点，便可进行下一次操作；
            2. 在将元素置入queue之前，我们仍需要判断其是否为null，如果为null，证明子树到这里便结束了，便不可以将该元素置入queue，否则会造成null pointer的问题
4. 代码：
```java
public class Codec {

    // Encodes a tree to a single string.
    public String serialize(TreeNode root) {
        String res = new String();
        Queue<TreeNode> todo = new LinkedList<TreeNode>();
        if(root == null){
            return null;
        }
        todo.add(root);
        res += root.val+",";
        while(!todo.isEmpty()){
            TreeNode node = todo.poll();
            if(node.left == null){
                res += "null,";
            }
            else{
                res += node.left.val+",";
                todo.add(node.left);
            }
            if(node.right == null){
                res += "null,";
            }
            else{
                res += node.right.val+",";
                todo.add(node.right);
            }
        }
        return res;
    }

    // Decodes your encoded data to tree.
    public TreeNode deserialize(String data) {
        if(data == null){
            return null;
        }
        String[] nodes = data.split(",");
        TreeNode root = new TreeNode(Integer.valueOf(nodes[0]));
        Queue<TreeNode> todo = new LinkedList<TreeNode>();
        int size = 1;
        todo.add(root);
        while(!todo.isEmpty() && size<nodes.length){
            TreeNode node = todo.poll();
            if(!nodes[size].equals("null")){
                node.left = new TreeNode(Integer.valueOf(nodes[size]));
                todo.add(node.left);
            }
            size++;
            if(!nodes[size].equals("null")){
                node.right = new TreeNode(Integer.valueOf(nodes[size]));
                todo.add(node.right);
            }
            size++;
        }
        return root;
    }
}

```

#### 3. 力扣261.Graph Valid Tree
https://leetcode.com/problems/graph-valid-tree/
1. 题目：给予点的数量和所有的无向边（存储在一个二维数组中），判断是否可以构成一棵树
2. 树的性质：
       1. 边的数量=点的数量-1
       2. 所有点连通
       3. 无环
3. 思路：
       
       根据上面给的性质，我们分别进行验证即可，其实点和边的数量不做判断也可，因为当这一点不满足时，其他两点也必然不同时满足（自己画图推导一下即可知道）
       1. 最好验证的就是第一点，虽然我们说了不需要判断，但是放于程序起始，可以迅速得出一些return false的情况，可以在一定程度上加快解题运行速度
       2. 所有点连通，这里我们使用bfs，主要思路是查看从根节点开始是否能遍历到所有的点
              1. 先准备点喝neighbor的数据，使用hashmap记录，key值是点，value是每个点的neighbor组成的set（去重）
              2. 从根节点开始使用基础的bfs遍历，每处理完一个点，将这个点置入result array，最后判断result的size和给予的点的数量是否相同，即可知晓是否连通（是否遍历到了所有的点）
       3. 是否有环：在bfs中，我们会将处理完的点置入array，但是如果这个点已经在array中出现过，便说明有环，我们直接return false
       
       注意：我们准备所有的点及其neighbor时，因为是给予的是无向边，我们需要将两个点分别加入到两个点对应的neighbor set中，这就造成了一定的重复，但是我们又不能不这样做，因为这是个无向的图，而且我们不知道两个点哪个先被遍历到，如果先遍历到的那个点的neighbor set中，没有记录另外一个点，那么这两个点的连通性就被错误的判断为不连通了；但是在bfs中，我们处理完这两点中其中的一个点，我们已经知晓这两点是连通的，便可以在另一个点的neighbor set中将这个重复删除，以节省时间

4. 代码：
```java
class Solution {
    public boolean validTree(int n, int[][] edges) {
        
        if(n < 1 || n != edges.length +1){
            return false;
        }
        
        Map<Integer, Set<Integer>> map = new HashMap<>();
        
        for(int i=0; i<n; i++){
            map.put(i,new HashSet<>());
        }
        for(int[] edge: edges){
            map.get(edge[0]).add(edge[1]);
            map.get(edge[1]).add(edge[0]);
        }
        
        Queue<Integer> todo = new LinkedList<Integer>();
        Set<Integer> finished = new HashSet<Integer>();
        
        todo.add(0);
        while(!todo.isEmpty()){
            int node = todo.poll();
            if(finished.contains(node)){
                return false;
            }
            for(int neigh: map.get(node)){
                todo.add(neigh);
                map.get(neigh).remove(node);
            }
            finished.add(node);
        }
        
        return finished.size() == n;
        
    }
}
```