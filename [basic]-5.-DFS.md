## DFS
### outline
```
1. 适用情况
2. 解题思路
3. 例题：组合（78，90）变种组合（39，40），排列（46，57），图中的搜索及遍历（52 Nqueens，126 wordladder）
```
### 1. 适用情况
#### 1. 与bfs：
 
  前一章节中，bfs一般是根据层级，求最短路径的长度，可以横向遍历出一个图的深度，然而如果需要遍历出所有的路径，那么则需要一个纵向的遍历，dfs便适用于这种获取所有路径的情况
#### 2. 主要应用场景：
1. 排列（时间复杂度n！，因为必须所有元素都包括在内）
2. 组合（时间复杂度2的n次方，因为每个元素只有两种情况：取或者舍）
3. 图的遍历
### 2. 解题思路：

### 3. 栗子：
#### 1. 组合：力扣90. SubsetsII （基础题型：力扣90，变种题型：combination sum系列）
#### 已更新！请查看第二个栗子中的更新信息
https://leetcode.com/problems/subsets-ii/
1. 题目：给予一个数组（可能有重复数字），求该数组可能组成的所有子集
2. 思路：
     
     本题是经典的组合combination问题，使用dfs+backtracking解决，但是如果有重复数字，继续使用普通的backtracking模板，则会造成重复的情况，因此需要去重的判断语句，如何考虑这个去重的判断呢？以数列[1,2,2]为例
     1. 首先考虑重复的情况，比如我们需要一个长度为2的子集，那么可能会出现：[1,2']和[1,2"]；虽然两个2是两个位置上的数字，但是却没有被识别为同一种情况，于是我们得出结论：重复情况是当一个数字被取出后，之后当值相同的数字被取出时，虽然位置不同，但是值相同，于是没有被识别出来，依旧按照传统的backtrack思路被置入subset
     2. 于是我们需要加入一个长度等于数列的boolean数组visited，每次一个数字被访问了，将对应值置为true，首先我们需要确定，当前处理的数字所在的位不是当前处理子集的第一位，因为这种情况下，代表该数字在这个子集中是第一次被取出，并不存在重复的问题；
     3. 随后一个数字第二次被处理到时，我们只要查看他前面的数字是否被使用过，如果没有被使用过，则说明是重复（文字解释不清，请画图子集推导一哈），这实际是实施了一个默认的等级制度，即相同的数字，靠左的数字优先级较高，如果一个数字左边的数字（等级比他还高的相同数字）都没有被visit过，他更不应该被visit

     解决了这个问题之后，直接使用backtracking模板，需要注意的是必须先sort整个函数，使相同的数字排列在一起，否则上述查重过程不成立
     1. 主函数中for循环每次处理不同长度的子集
     2. 递归程序：
          1. 递归的退出：子集的长度到达我们主程序里的长度需要
          2. 递归的拆解：先判断是否重复，不重复的话将这一位置入subset，visited置为true，递归子集余下的几位
          3. backtrack：递归退出后删除上一次传入visited和subset的数字
3. 代码：
```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> res = new ArrayList<>();
        boolean[] visited = new boolean[nums.length];
        for(int i=0; i<=nums.length; i++){
            dfs(i, 0, visited, nums, new ArrayList<Integer>(),res);
        }
        return res;
        
    }
    
    private void dfs(int len, int start_index, boolean[] visited, int[] nums, List<Integer> subset, List<List<Integer>> res){
        if(len ==subset.size()){
            res.add(new ArrayList<Integer>(subset));
            return;
        }
        
        for(int i=start_index; i<nums.length; i++){
            if(i!=start_index && nums[i] == nums[i-1] && !visited[i-1]){
                continue;
            }
            subset.add(nums[i]);
            visited[i] = true;
            dfs(len, i+1, visited, nums, subset, res);
            subset.remove(subset.size()-1);
            visited[i] = false;
        }
    }
}
```
#### 2. 更新：2020.3.1 关于上题中可以不使用visited的优化,以及查重语句的深入理解
新的查重语句：if(i!=start_index && nums[i] == nums[i-1]）continue;
这里我们举一个栗子，比如数组：[1‘,1’‘,1’‘’,1‘’‘’,2‘,2‘’] ,假设我们现在正在找长度为2的数组，结果应该为：[1,1],[1,2],[2,2]，我们走一遍[1,1]的过程，来查看是新语句如何查重的，便可以得知为什么visited是不必要的
1. start index = 0，i = 0，将1‘置入subset，开始下一层递归（找到第一个数，开始找第二个）
2. start index = 1，i = 1，找到1’‘，不满足if中的i！=startindex，于是符合条件，置入subset，下一层递归
     1. start index = 2， 长度满足，return
     2. return之后，subset删除1’，i++，
3. start index = 1，i = 2，找到1‘’‘，i！=start index 且跟nums[i-1](nums[1])同为1，continue，i++
4. start index = 1，i = 3，找到1’‘’‘， i！=start index 且跟num[i-1](nums[2])同为1，continue，i++
5. 所有以1’为第一元素的[1,1]自己寻找完毕，当下一次以1‘’为底时，start index = 0，所以无论走到哪个1，都会被if查重语句continue，因此我们得到的，只是由1‘和1’‘组成的唯一子集

通过上述例子，我们可以看到，每次return的时候，不仅会删除subset里面的数，更是return回了上一层的start index，（具体而言，subset中有一个元素的时候，start index=0， 两个的时候是第一层起始数字的index，三个的时候是第二层起始数字的index，不会因为新一层的递归而改变）而第一次做题的时候没有意识到这一点，错误的认为start index仍然是每层新递归的起始元素，于是加入了visited；现在来看，因为start index的return， 我们只需要判断是否与前一个元素相同即可，关于start index和i的判断，便会自动替代visited的部分功能

虽然visited不再使用，但是阶级思想仍然被使用，即相同数字，越靠左的数字优先取用，而visited在排列算法中，是必须的

#### 3. 排列：leetcode47.permutation II（基础题型：46. permutation I）
https://leetcode.com/problems/permutations-ii/
1. 题目：给予一个数组，内有重复数字，求所有的不同排列
2. 与组合的对比：
      1. 有什么区别？是否可以将排列理解为求长度为数列长度的子集？
         
      不可以！其实所有的排列，都是同一种长度为数组长度的子集，而且我们在dfs中，必须循环遍历整个数组，以保证每个数字都被使用到，而非之前组合的start index。

      2. 如何解排列的相关？
 
      具体的做法仍是dfs+backtracking，新加的东西是我们提到的visited，记录每一种情况每个点的访问情况，并且在dfs的循环中，不再传入start index从左至右，而是从0开始每次都要遍历检查数列中的每个元素；阶级思想在排列中仍然适用，用于解决相同数字组成相同组合情况的去重
3. 思路：
      本题中，仍存在重复的问题，我们先讨论一下重复的情况以及如何去重，以[1,1,2]为例

      1. 重复的出现情况：[1,1',2]与[1',1,2]相同，但是我们不能知晓其中的不同
      2. 重复的解决：使用visited与阶级思想
            1. 这里我们仍然认为相同的数字，优先取用左边的，即无论怎样组合，1永远在1’的左边
            2. 我们使用visited，每当一个数字被使用，将其置为true
            3. 由于阶级思想我们可知，一个数字被使用时，其左侧相同的数字必须已经被使用过，否则会被认为是重复，于是我们先检查其左侧的数字是否相同，如果相同且未被使用，那我们便可知，其右侧的低阶层数字更不应该被使用，我们继续continue

      去重完成后，我们可以进行解题

      1. 建立相关res，visited，subset
      2. 开始dfs：
           1. 退出条件：达到长度要求
           2. 拆解的检查：每次都从头至尾遍历整个数组，如果访问过，continue；如果重复，continue
           3. 拆解：符合条件的，在subset中加入该数字，修改visited，进行下一层递归
           4. backtrack：删去subset中最后的一个数字，visited回调
      3. 返回res
3. 代码：
```java
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        int[] visited = new int[nums.length];
        Arrays.sort(nums);
        dfs(nums, visited, new ArrayList<Integer>(), res );
        return res;
    }
    
    private void dfs(int[] nums, int[] visited, List<Integer> perm, List<List<Integer>> res){
        if(nums.length == perm.size()){
            res.add(new ArrayList(perm));
            return;
        }
        
        for(int i=0; i<nums.length; i++){
            if(visited[i] == 1){
                continue;
            }
            if(i!=0 && nums[i] == nums[i-1] && visited[i-1] == 0){
                continue;
            }
            perm.add(nums[i]);
            visited[i] = 1;
            dfs(nums, visited, perm, res);
            perm.remove(perm.size()-1);
            visited[i] = 0;
        }
    }
}
```
#### 4. 无敌经典backtrack：51. N-Queens
https://leetcode.com/problems/n-queens-ii/
1. 题目：给予一个N*N的棋盘，现在要在棋盘中放置N个queen（请查看国际象棋规则，queen每步可以走的范围是水平，竖直，以及四个45°方向），要求N个queen互相之间不能互吃（不在彼此可以一步进攻到的路线上）
2. 思路：

      本题看似复杂，其实思路很明确，我们可以类比之前排列的backtrack分为以下几步：
      
      1. 遍历棋盘，每次遍历获取一个坐标（类比：遍历数组）
      2. 检查棋盘，检查假设在这个坐标上放置一个queen，这个queen的进攻路径上有无其他queen（类比：查是否visited，是否重复）
      3. 拆解，如果有，则continue；如果没有，则记录下这个queen（类比：subset或visited添加元素）
      4. 递归：带着新加的queen，进行下一次递归（排列的下一层递归），递归的退出:获得了相应数量的queen（排列递归出口：子集的数量==数组的数量）
      5. backtrack，删除上一次添加的queen（排列的backtrack）

      因此我们可以看出，这道题无非是之前的backtrack加入了一些较为复杂的判断机制，本质并无区别，不过我们可以进行一些优化，并思考一些细节：
 
      1. 如何检查进攻路径？ 

      我们已经有一个模拟棋盘的二维数组，检查横向和竖向很好办，如何检查45°方向？ 我们仅需利用坐标轴知识，两个点与坐标轴呈四十五度角的条件是：两点组成的线斜率为1，及：|x-a|=|y-b|（设两点的坐标分别为（x,y）,(a,b)），利用Math.abs即可实现
     
      2. 一个优化：
       
      皇后的进攻路径包括水平竖直方向，而且我们要在N*N的棋盘中找N个queen，于是我们可以推导出每一行或者每一列中，会且只会存在一个queen；于是我们可以将问题简化为：从左至右，为每一列找到该列中queen的位置（用行也可），而且在检查时，我们只需检查该列左侧的棋盘范围即可，每次递归，直接传入col参数，每次加一，这样可以大大节省检查和遍历的时间

      至此，本题大致思路已经总结完毕，之后还有一步，便是将queen的结果输出
3. 代码：
```java
public class Solution {
    public List<List<String>> solveNQueens(int n) {
        char[][] board = new char[n][n];
        for(int i = 0; i < n; i++)
            for(int j = 0; j < n; j++)
                board[i][j] = '.';
        List<List<String>> res = new ArrayList<List<String>>();
        dfs(board, 0, res);
        return res;
    }
    
    private void dfs(char[][] board, int colIndex, List<List<String>> res) {
        if(colIndex == board.length) {
            res.add(construct(board));
            return;
        }
        
        for(int i = 0; i < board.length; i++) {
            if(validate(board, i, colIndex)) {
                board[i][colIndex] = 'Q';
                dfs(board, colIndex + 1, res);
                board[i][colIndex] = '.';
            }
        }
    }
    
    private boolean validate(char[][] board, int x, int y) {
        for(int i = 0; i < board.length; i++) {
            for(int j = 0; j < y; j++) {
                if(board[i][j] == 'Q' && (x + j == y + i || x + y == i + j || x == i))
                    return false;
            }
        }
        
        return true;
    }
    
    private List<String> construct(char[][] board) {
        List<String> res = new LinkedList<String>();
        for(int i = 0; i < board.length; i++) {
            String s = new String(board[i]);
            res.add(s);
        }
        return res;
    }
}
```

#### 5. bfs+dfs 126. Word Ladder II
https://leetcode.com/problems/word-ladder-ii/
1. 给予一个start word， 一个end word，以及一个wordlist，求从start word开始，每次变换一位字母，最终到达end word的所有最短路径，且每次变换必须在word list中（其实就是求word ladderI的所有路径）
2. 思路：

      从word ladder I中我们知道，获取最短路径就是从begin word开始，遍历所获取的所有neighbors，直至到达endword，获取所有路径使用dfs+backtracking即可，但是其中还有一个问题：如何保证dfs获取的都是最短路径？如何保证不会走入一个循环？
       
      1. 我们引入一个distance的概念，从begin word开始，改变一个字母到达的neighbor，distance为1，需要改变两个字母的，距离为2；这一步骤可以轻松通过bfs解决
      2. 由distance的概念我们可知，由begin word到end word的最短距离，就是每次前进，都保证distance比上一次的+1，即每次都往前前进了一步，如果没有前进，直接continue略去本次循环，我们将distance作为参数传入递归，每次判断是否+1，这样便保证了不会走入循环，获得最短路径

      由此，我们得出思路：bfs得出neighbors和distance + dfs获取所有最短路径
3. 代码：
```java
class Solution {
    public List<List<String>> findLadders(String beginWord, String endWord, List<String> wordList) {
        List<List<String>> res = new ArrayList<>();
        Map<String, ArrayList<String>> neighbors= new HashMap<String, ArrayList<String>>();
        Map<String, Integer> distance = new HashMap<String, Integer>();
        
        bfs(beginWord, endWord, neighbors, distance, wordList);
        dfs(beginWord, endWord, new ArrayList<String>(), neighbors, distance, res);
        
        return res;
    }
    
    private void bfs(String beginWord, String endWord, Map<String, ArrayList<String>> neighbors,
                    Map<String, Integer> distance, List<String> wordList){
        
        Set<String> newlist = new HashSet<String>(wordList);
        neighbors.put(beginWord, new ArrayList<String>());
        for(String word: newlist){
            neighbors.put(word, new ArrayList<String>());
        }
        
        Queue<String> todo = new LinkedList<String>();
        todo.add(beginWord);
        distance.put(beginWord,0);
        
        int n = beginWord.length();
        while(!todo.isEmpty()){
            int size = todo.size();
            for(int i=0; i<size; i++){
                String doing = todo.poll();
                char[] chs = doing.toCharArray();
                for(int j=0; j<n; j++){
                    for(char t = 'a'; t < 'z'; t++){
                        char old = chs[j];
                        chs[j] = t;
                        String temp = String.valueOf(chs);
                        if(newlist.contains(temp)){ 
                            neighbors.get(doing).add(temp);
                            if(!distance.containsKey(temp)){
                                distance.put(temp,distance.get(doing)+1);
                                todo.add(temp);
                            }  
                        }
                        chs[j] = old;
                    }
                }
            }
        }
    }
    
    private void dfs(String beginWord, String endWord, List<String> path, Map<String, ArrayList<String>> neighbors,
                     Map<String, Integer> distance, List<List<String>> res){
        
        path.add(beginWord);
        if(beginWord.equals(endWord)){
            res.add(new ArrayList<String>(path));
        }
        else{
            for(String next: neighbors.get(beginWord)){
                if(distance.get(next) == distance.get(beginWord) + 1){
                    dfs(next, endWord, path, neighbors, distance, res);
                }
            }
        }
        path.remove(path.size()-1);
    }
}
```