## DFS
### outline
```
1. 适用情况
2. 解题思路
3. 例题：排列（78，90），组合，图中的搜索及遍历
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
#### 1. 组合：力扣90. SubsetsII （基础题型：力扣90）
https://leetcode.com/problems/subsets-ii/
1. 题目：给予一个数组（可能有重复数字），求该数组可能组成的所有子集
2. 思路：
     
     本题是经典的组合combination问题，使用dfs+backtracking解决，但是如果有重复数字，继续使用普通的backtracking模板，则会造成重复的情况，因此需要去重的判断语句，如何考虑这个去重的判断呢？以数列[1,2,2]为例
     1. 首先考虑重复的情况，比如我们需要一个长度为2的子集，那么可能会出现：[1,2']和[1,2"]；虽然两个2是两个位置上的数字，但是却没有被识别为同一种情况，于是我们得出结论：重复情况是第一个次一个数字被取出后，在之后一个同样的数字被取出时，没有被识别出来，依旧按照传统的backtrack思路被取出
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
#### 2. 特殊情况的组合：力扣40. Combination Sum II（基础题型：39. Combination Sum）
https://leetcode.com/problems/combination-sum-ii/
1. 题目：给予一个数列，里面包含重复数字，和一个target，求出所有不重复的子集，使得没个子集内的数字加和为target，且子集内一个数字只能使用一次
2. 思路：

      本题与subset的重要区别在于，查重的情况不同，
    
      
