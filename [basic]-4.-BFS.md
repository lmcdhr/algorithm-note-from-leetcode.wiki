### 未完成：力扣444
## BFS 
### outline:
#### 1. 应用场景
#### 2. 要点
#### 3. 例题
1. 树类：力扣102，103，107，297，261（层序遍历）
2. (图)拓扑类：大公司OA必考题！力扣207，210，444（拓扑排序）
3. 棋盘矩阵类：力扣133（图的遍历），200（矩阵棋盘连通块），130，286，317（连通块及变种），127，1197（最短路径长度）

### 1. 应用场景
#### 1. 图的遍历：
1. 二叉树的层级遍历（level order traversal）：层级遍历，树的序列化与反序列化，树的性质
2. 拓扑排序（topological sorting）（有向无环图）
3. 连接面问题（connected component）
#### 2. 图的最短路径（bfs求最短路径的长度，dfs是遍历出所有的路径，如果需要所有的最短路径，则需要dfs+bfs，栗子请看dfs的word ladder2一题）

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
6. 一些问题中，尤其是无向图或者无法确定是否有环的图，我们需要加入一个set，名为visited，里面存储我们已经访问过的元素，并在bfs内部加入判断语句判断是否当前处理的元素已经被访问过，这样可以防止图中的loop
#### 3. 时间复杂度和空间复杂度
1. 时间：整个bfs遍历所有点和边走一次：树上O(n)；图上O(m(边)+n(点))，但是图上一般边>点，最坏情况O(n²)，因为边的数量最多是n²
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

#### 4. 图中的基础bfs遍历：力扣133. Clone Graph
1. 题目：给予一个起始点，他具体化于node类，里面保存了点的val和他的neighbor组成的arraylist，要求deep copy这个图，返回新的起始点
2. 思路：
     
     本题的要点在于使用bfs从起始点开始遍历一个图，获取所有的node和其对应的neighbor array
     1. 从一个点开始，建立linkedlist，所有点的集合nodelist和以及新点旧点对应关系的hashmap，和一般bfs一样，每次poll一个点，判断我们是否已经获取了这个点，如果没有，则将这个点置入nodelist，用for循环将该点所有的neigh置入新的neighbor list，并将neighbor置入linkedlist中继续向下一层遍历
     2. 接下来deep copy，现在我们获取了所有点nodelist，以及他的所有neighbor组成的array，我们只需要每次从nodelist提取一个点，新建一个node类的对象，copy所有信息进去即可，不过需要注意的是，我们copy neighbor的时候，进入新的neighbor set的必须是对应的新建立的node对象，第一次做的时候没有注意到这个问题

3. 代码：
```java
class Solution {
    public Node cloneGraph(Node node) {
        if(node == null){
            return node;
        }
        
        // 1. get all the nodes into a list using bfs
        List<Node> nodelist = new ArrayList<Node>();
        nodelist = getNodes(node);
        
        // 2. copy nodes
        Map<Node, Node> map = new HashMap<Node, Node>();
        for(Node nodes: nodelist){
            map.put(nodes, new Node(nodes.val));
        }
        
        // 3. copy neighbours
        for(Node nodes: nodelist){
            Node new_node = map.get(nodes);
            for(Node neigh: nodes.neighbors){
                Node new_neigh = map.get(neigh);
                new_node.neighbors.add(new_neigh);
            }
        }
        
        return map.get(node);
    }
    
    private ArrayList<Node> getNodes(Node node){
        ArrayList<Node> nodelist = new ArrayList<Node>();
        
        Queue<Node> todo = new LinkedList<Node>();
        todo.add(node);
        nodelist.add(node);
        
        while(!todo.isEmpty()){
            Node node1 = todo.poll();
            for(Node neigh : node1.neighbors){
                if(nodelist.contains(neigh)){
                    continue;
                }
                todo.add(neigh);
                nodelist.add(neigh);
            }
        }
        
        return nodelist;
    }
}
```

#### 5. 拓扑排序：力扣207. Course Schedule（类似题型：210）
https://leetcode.com/problems/course-schedule/
1. 给予课程的数量，和一个二维数组，里面每一个小数组包含了一个课程和他的先修课（prerequisite），在上一个课程之前，必须先上他的先修课，现在要求我们按照给予的课程顺序以及课程数量，判断是否可以完成所有的课程
2. 拓扑类问题的基本思路：
      1. 拓扑排序的基本要求是：图是一个有向无环图，需要先对图本身进行判断
      2. 一般我们需要利用每个点的入度 indegree作为是否将一个点置入queue（是否到达了下一层）的条件，一般情况，在一个点的入度为0的时候，代表这个点是目前这个图的起始点，因为没有从另一个点出发，到达这个点的边了（入度的定义），所以我们每处理完一个点，需要将他所有neighbor的入度-1， 我们便可以从中查找入度为0（下一层）的点，继续向下进行遍历
      3. 由此我们可知，拓扑排序之前，我们需要准备图的点和neighbor信息，以及每个点的indegree，并且通过indegree筛选出一批起始点，从这些起始点开始bfs
3. 本题出现的问题：
   
     做这道题的时候，对于java数据结构的使用出现了问题，尤其是数组和arraylist的格式问题
4. 延展：
      1. leetcode210：不但需要判断，而且输出这个拓扑排序，我们每次处理完一个点后，按序将其记录在一个array中即可
      2. 但是210中，题目给出了限定条件:只有一个起始课程（只有一个拓扑排序序列），因此可以使用bfs，但是如果有多个起点，则使用dfs，遍历所有起始课程更为方便
5. 代码：
```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        
        List[] neighbors = new ArrayList[numCourses];
        int[] indegree = new int[numCourses];
        for(int i=0; i<numCourses; i++){
            neighbors[i] = new ArrayList();
        }
        
        // get indegree, add neighbors
        for(int i=0; i<prerequisites.length; i++){
            int pre = prerequisites[i][0];
            int after = prerequisites[i][1];
            neighbors[pre].add(after);
            indegree[after]++;
        }
        
        //get the start point;
        Queue<Integer> todo = new LinkedList<Integer>();
        for(int i=0; i<indegree.length;i++){
            if(indegree[i] == 0){
                todo.add(i);
            }
        }
        
        //bfs
        List<Integer> finished = new ArrayList<Integer>();
        while(!todo.isEmpty()){
            int course = todo.poll();
            for(int i=0; i<neighbors[course].size();i++){
                int neigh = (int)neighbors[course].get(i);
                indegree[neigh]-- ;
                if(indegree[neigh] == 0){
                    todo.add(neigh);
                }
            }
            finished.add(course);
        }
            
        return finished.size() == numCourses;     
    }
}
```
#### 6. 变种拓扑：力扣444. Sequence Reconstruction
#### 7. 矩阵BFS：力扣200. Number of Islands（类似题目：力扣130.Surrounded Regions）
https://leetcode.com/problems/number-of-islands/
https://leetcode.com/problems/surrounded-regions/
1. 题目：不知道的，不如回家卖红薯
2. 注意事项：
      1. 每个点的坐标储存，使用新建的Coordinate类
      2. graph中的BFS中获取四个不同方向的neighbor，要学会使用方向向量（见代码）
3. 思路：（BFS解法）
      1. 这道题的思路可以抽象为在一个二维矩阵（图）中获取连通块问题
      2. 我们从第一个为1的点出发，使用bfs遍历其在图边境之内的neighbor，每遍历到一个值也为1的点，将其置为0，并在bfs结束的时候将count++，意为找到了并遍历完了一个连通块
      3. 遍历搜索其余剩下的值为1的点，使用同样的方法，直至找不到值为1的点，返回count即为连通块数量
4. 代码：
```java
class Coordinate{
    public int x;
    public int y;
    public Coordinate(int x, int y){
        this.x = x;
        this.y = y;
    }
}

class Solution {
    
    public int numIslands(char[][] grid) {
        if(grid == null || grid.length == 0 || grid[0].length == 0){
            return 0;
        }
        
        int n = grid.length;
        int m = grid[0].length;
        int res = 0;
        
        for(int i=0; i<n; i++){
            for(int j=0; j<m; j++){
                if (grid[i][j] == '1'){
                    Coordinate cor = new Coordinate(i,j);
                    this.bfs(cor,grid);
                    res ++;
                }
            }
        }
        
        return res;
    }
    
    public void bfs(Coordinate cor, char[][] grid){
        int[] direction_x = {0,1,0,-1};
        int[] direction_y = {1,0,-1,0};
        int x = cor.x;
        int y = cor.y;
        grid[x][y] = '0';
        
        Queue<Coordinate> todo = new LinkedList<Coordinate>();
        todo.add(cor);
        while(!todo.isEmpty()){
            Coordinate doing = todo.poll();
            for(int i = 0; i<4; i++){
                Coordinate new_cor = new Coordinate(doing.x+direction_x[i], doing.y+direction_y[i]);
                if(this.inbound(new_cor, grid) && grid[new_cor.x][new_cor.y] == '1'){
                    todo.add(new_cor);
                    grid[new_cor.x][new_cor.y] = '0';
                }
            }
        }
    }
    
    public boolean inbound(Coordinate cor, char[][] grid){
        
        int x = cor.x;
        int y = cor.y;
        int m = grid.length;
        int n = grid[0].length;
        if(x<0 || y<0 || x>m-1 || y>n-1){
            return false;
            
        }
        else {
            return true;
        }
    }
}
```
#### 8. 变种连通块：力扣286. Walls and Gates （进阶题型：力扣317. Shortest Distance from All Buildings）
https://leetcode.com/problems/walls-and-gates/
https://leetcode.com/problems/shortest-distance-from-all-buildings/
1. 题目：用一个二维矩阵模拟一个平面地图，其中0代表gate，Integer.maxValue（INF）代表空地，-1代表墙，墙不可穿过，只能绕行，返回这个矩阵，且将每个空地到最近的gate的距离更新到矩阵中，如果无法达到gate，值保持INF不变
2. 思路：
      
     一般的连通块问题，写出一个for循环从第一个连通点开始即可，然而本题中，要求输出每个点到一个gate的最短距离，于是我们便不能从某一个连通点开始，需要一次性将所有gate的坐标置入queue，随后每次处理距离这些gate距离相同的INF点（同一个层级的neighbor），而被遍历到的INF点，便注定了第一次被遍历到的时候，所获得的level（层次）便是到gate的最短距离，因为我们从距离gate最近的第一层，一直遍历到最后一层，逐层递进，所以第一次获得的值必定是最小值，具体思路可以化解为：
     1. 遍历整个图，将值为0的gate置入queue
     2. 进行bfs，将neighbor中的INF点的值置为上一层点的值+1，不过在bfs中需要加入判断条件，即需要更新值的点的值必须是INF，既不能是gate或者是墙，也不能已经被赋过值（会造成不是最短距离的问题），且必须在矩阵的范围内，完毕后将该点置入queue
     3. queue中的元素遍历完毕，返回新的矩阵
3. 力扣317 思路：（代码就不给出了）
     
     这道题的本质与286并无区别，找到一个距离所有出口最近的点，无非就是将单纯的距离最近的出口，变为距离所有出口距离的加和，于是我们我们需要额外准备一个二维矩阵保存距离，以及一个访问次数矩阵visited确保图的连通性（里面保存每个点被访问的次数，如果一个点可以达到所有n个出口，那么这个矩阵中对应的点的数值应该==n）；除此之外，我们需要做的只是 bfs遍历每个出口，并将距离（层级）加入到距离矩阵
     1. 准备好距离矩阵和visited矩阵，for循环寻找到一个出口点
     2. 进行bfs层级遍历（需要size的for循环，286不需要for循环是因为起点自身的值就是0，直接+1进行利用即可），需要确保不重复访问一个neighbor点，且neighbor点在矩阵范围内，将每一层内的点的distance值进行更新，处理之后，在对应的visited矩阵中将访问次数+1
     3. 遍历完所有出口点，这时获得了一个所有点距离所有出口的距离加和，遍历访问矩阵和原矩阵，原矩阵中每个为0（空地）的点，visited中对应的值应该等于出口的数量，意为可以达到全部出口，并通过打擂台的方式获取最短distance，如果找不到visited达标的点，说明任何一个点都无法达到所有出口，返回-1
4. 代码：
```java
class Solution {
    
    static int MAX = 2147483647;
    
    public void wallsAndGates(int[][] rooms) {
        int m = rooms.length;
        if(rooms == null || m == 0){
            return;
        }        
        int n = rooms[0].length;
        
        Queue<int[]> todo = new LinkedList<int[]>();
        for(int i=0; i<m; i++){
            for(int j=0; j<n; j++){
                if(rooms[i][j] == 0){
                    todo.add(new int[]{i,j});
                }
            }
        }
        
        int[] direction_X = {0,1,0,-1};
        int[] direction_Y = {1,0,-1,0};
        while(!todo.isEmpty()){
            int[] doing = todo.poll();
            for(int i=0; i<4; i++){
                int x = doing[0] + direction_X[i];
                int y = doing[1] + direction_Y[i];
                if(x<0 || y<0 || x>m-1 || y>n-1 || rooms[x][y] != this.MAX){
                    continue;   
                }
                else{
                    rooms[x][y] = rooms[doing[0]][doing[1]] + 1;
                    todo.add(new int[]{x,y});
                }
            }
        }    
    }
    
}
```
#### 9. 抽象bfs最短路径之一：力扣1197. Minimum Knight Moves
https://leetcode.com/problems/minimum-knight-moves/
1. 题目：给予一个无限大棋盘位于中心的🐎，马走日（一个坐标变1，另一个变2，一共8中不同变化），以及一个终点坐标，求这个🐎走到终点最快需要几步？
2. 思路：
  
     棋盘（矩阵）求最短路径的长度，不难想到bfs，但是棋盘无限大，如果对所有方向进行bfs，必定会产生大量无用路径，于是这道题的难点在于对程序的优化，其实就是对不必要情况的省略问题
     1. 棋盘类似坐标轴，共有四个象限，不过这四个象限互相对称，而且终点坐标只可能存在于某一个象限中，于是我们可以将所有的问题转移到第一象限中来；具体做法为，将矩阵的范围限制为正数坐标，将终点坐标取绝对值
     2. 但是这种做法会使一些情况失效，比如我们任取一个距离x轴和y轴距离为1的点（1，1），最优解是从原点先走到第二象限的（-1，2），随后往回走到（1，1），但是如果我们只是使用第一象限的坐标，最优解便被砍掉了，于是我们发现必须为两个坐标轴各加上-1以满足这些距离坐标轴为1的情况；那需不需要增加-2或其他呢？并不用，画图便可知

     在进行了优化之后，我们便开始bfs，这里还有另外一步优化，我们可以同时从起点和终点开始bfs，这样把时间复杂度从8的l次方（l是路径长度）优化到了8的二分之l次方，效果非常明显，但是答案的程序并没有给出，不过在下一题word ladder中，给出了这种优化办法；现在我们开始答题：
     1. 转化终点坐标，从起点开始进行bfs
     2. 每次走8个方向（🐎走日）获取合法的neighbors，距离++
     3. 如果走到了终点坐标，输出距离+1即为最短距离；
3. 代码：
```java
class Solution {
    
    private final int[][] DIRECTION = new int[][]{{2,1},{2,-1},{-2,1},{-2,-1},{1,2},{1,-2},{-1,2},{-1,-2}};
    
    public int minKnightMoves(int x, int y) {
        
        x = Math.abs(x);
        y = Math.abs(y);
        
        Queue<int[]> todo = new LinkedList<>();
        todo.add(new int[]{0,0});
        
        Set<String> finished = new HashSet<String>();
        finished.add("0,0");
        
        int count = 0;
        while(!todo.isEmpty()){
            int size = todo.size();
            for(int i=0; i<size; i++){
                int[] doing = todo.poll(); 
                if(doing[0] == x && doing[1]==y){
                    return count;
                }
                for(int[] direc: DIRECTION){
                    int new_x = doing[0] + direc[0];
                    int new_y = doing[1] + direc[1];
                    if(!finished.contains(new_x+","+new_y) && new_x >= -1 && new_y >= -1 ){
                        todo.add(new int[]{new_x, new_y});
                        finished.add(doing[0]+","+doing[1]);
                    }
                }
                
            } 
            count++;
        }
        return -1;
    }
}
```
#### 10. 抽象bfs最短路径之二：力扣127. Word Ladder
https://leetcode.com/problems/word-ladder/
1. 题目：给予一个起始单词begin，一个结束单词end，以及一个单词的list，那么从起始单词begin开始，中间每次只改变单词的某一个字母（任意一位），且改变后的单词必须出现在list中，最终达到结束单词end，最短需要几次变换？
2. 思路：

      这道题虽然给出的是单词，但是其实单词每次变换一个字母，便是图从一个点达到其neighbors的过程，只不过从图中的上下左右变成了单词中的某一位字母变化，由此我们可知，一个单词的neighbors可能有26*l个（l为单词长度）得知这个思路，我们仍需要注意以下事项
      1. 单词的变换其实是一个无向有环图，因为我这次变了一位，下次可能变回来，这就造成的loop，我们需要一个visited set帮助我们保证不会重复访问
      2. 这道题每个单词要遍历26*l次邻居，时间复杂度很大，是26*l*n（n是路径长度），我们可以从起点和终点同时出发，使数量级下降一半，加快进程
      3. 字符串的处理，char[] 更为快捷
    
      接下来我们开始答题：
      1. 建立两个set和queue，分别处理从起点和终点开始的两条路径
      2. 开始bfs，不过要加入一个begin和end参数互换的小程序（实现从两边开始依次处理），bfs过程中注意去重的问题
      3. 如果在下一步遇到了上一步处理的单词，返回step+1，如果程序结束了都没有遇到，则说明没有合法路径，返回0

3. 代码：
```java
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        
        int n = beginWord.length();
        if(n!=endWord.length() || endWord == null || beginWord == null || !wordList.contains(endWord)){
            return 0;
        }        
           
        Set<String> begin = new HashSet<String>();
        Set<String> end = new HashSet<String>();
        Set<String> finished = new HashSet<String>();
        Set<String> wordlist = new HashSet<String>(wordList);
        begin.add(beginWord);
        end.add(endWord);
        finished.add(beginWord);
        finished.add(endWord);

        int step = 1;
        while(!begin.isEmpty() && !end.isEmpty()){
            
            if(begin.size() > end.size()){
                Set<String> set = begin;
                begin = end;
                end = set;
            }
            Set<String> layer = new HashSet<String>();

            for(String doing: begin){
                char[] chs = doing.toCharArray();
                
                for(int i=0; i<n; i++){
                    for(char t = 'a'; t<'z'; t++){
                        char old = chs[i];
                        chs[i] = t;
                        String new_doing = String.valueOf(chs);
                        if(end.contains(new_doing)){
                            return step+1;
                        }
                        if(wordlist.contains(new_doing) && !finished.contains(new_doing)){
                            finished.add(new_doing);
                            layer.add(new_doing);
                        }
                        chs[i] = old;
                    }
                }
            }
            begin = layer;
            step ++;
        }
        return 0;
        
    }
}
```