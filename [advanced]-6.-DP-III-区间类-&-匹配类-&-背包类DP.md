## DP III

## 1. 区间类DP

#### 1. 题目类型：

   这类DP需要处理的是一段区间上的结果，例如在一段区间上，每次合并/舍弃一些元素，并得出新的结果，最后需要求得的结果一般是一个区间的最大值、最小值或者总值（建议先看例题）

#### 2. 题目思路：

   这类题目的思路较为tricky，一般我们dp的思路是从起始状态开始，或者从较简单的情况开始，逐步递推至最后结果/交复杂的状态，这类DP如果使用相同的思路，那么会使得搜索无法产生相同状态，换言之无法使用之前dp所产生的结果从而节约时间，这样就失去了dp相比于暴力dfs优势；

   这类区间类问题一般接近处理完整个区间的时候，情况是较为简单的，而头几次处理的时候情况较为复杂，借助之前我们说过的博弈类DP的思考方式，我们先从简单的思路开始思考，从而求出递推方程，所以我们一般从最后状态开始，例如:整个区间处理的最后一步，然后思考整个区间处理的倒数第二步，这样的好处是最后几步的处理过程往往最简单，而且后续的处理也可以用到这些状态的结果，这样也实现了记忆化搜索优化的目的

## 4. 栗子

### 1. 区间类DP

#### 1. 区间类经典题 lintcode 476. Stone Game

https://www.lintcode.com/problem/stone-game/description

1. 题目：

   给予一个数组代表很多堆石子，里面每个元素代表每堆石子的石子数量，现在我们通过两两合并的方式合并这些石子到一堆，合并的石子堆必须是相邻的两堆，而且这两堆石子合并的花费是两堆石子中石子数量的总和，求最后将这些石子和为一堆的最小花费

2. 思路：

   这道题有的人第一时间想到贪心，认为每次只要合并加和最小的那两个，那么一定最后合并的费用也是最少的，然而并不是，比如这个反例：[6,4,4,6]，我们根据贪心算法，第一时间合并4和4，变为[6,8,6]，随后变成[14,6]，最后变成20，整个过程花费8+14+20 = 42, 然而我们的最优解是先合并6和4,变成[10,4,6]，随后再合并4和6，最后变成20，整个过程花费10+10+20=40，少于贪心的42，所以说贪心算法极难证明正确性，面试里尽量不要使用

   如果按照正常思路来想，开始是[6,4,4,6]，我们随机合并一堆，有三种结果，三种结果的数组长度都是3，再往下一步数组长度就是2，最后是1，这就是一个暴力dfs求解办法，而且我们发现我们先生成了较长的数组结果，但是dp里我们一般先生成较短或者较为简单的结果，这样可以保证后续我们可以用的上这些结果，比如如果我们有[4,6]合并的结果，那么之后无论是[4,4,6]合并还是[6,4,4,6]合并，我们都能用得上；因此我们发现这种想法的问题：想反了

   这里我们换一个栗子：[6,4,3,5,7],根据之前说的新思路，这次我们从最后开始想，最后那步是什么呢？就是最后两堆合成最后一堆的那个状态，而且这一步无论怎么合并，花费都是数组的sum也就是25，虽然结果一样，但是合成的这两堆有不同的可能，可能的情况有nums.length-1种，便是根据数组中间的空隙，分别将整个数组分为两半，例如我们在4和3中间切开，就变成了[6,4]和[3，5，7]的合并，也就是nums[0~1]和nums[2~4]的合并，合并的费用是两个子数组的和，sum[0~4]，现在我们知道了，这种切分方式的总花费是：两个子数组合并的费用，加上两个子数组形成的费用，对于切分点k=1，也就是sum[0~4]+cost(nums[0~1])+cost(nums[2~4])；随后的问题就是求得这两个子数组的cost，那么这两个子数组，我们也可以使用切分的办法来分别求得他们的结果，接下来的问题就变成了不断地求解左半边和右半边数组的子问题，这个问题会一直递归到切分到的数组长度为2（我的程序里是1，return 0），这样直接返回两个数组的和即可，这样我们就实现了整个步骤的推导：我们定义一个二维dp记忆矩阵，里面dp[i][j]代表一个从下标i到j这堆石子合并为一堆的最小花费，对于这个子数组，我们使用循环对这个子数组进行切分，对于一个数组的不同切分点，一直递归求解，随后return，并将不同切分结果中最小的那个填入dp数组，如果我们将切分位置下标记为k，那么推导方程可以记为：

```
   for(k from i to j):
       dp[i][j] = math.min(dp[i][j], dp[i][k]+dp[k+1][j]+sum[i,j])
```

   这样我们就实现了从最后状态推导最初状态的过程，最后的结果返回dp[0][nums.length-1]即可，即将整个数组合并的费用，这里还有一个小技巧，就是使用prefix sum求每次合并的费用，因为题目要求了合并的必须是连续的石子堆，因此我们可以使用prefix sum求出这段连续区间的和，在循环求解前，我们使用n²的时间预处理一下就可以了；本题还有一个需要注意的地方就是search函数里切分点for循环的范围，即[start,end)我们可以包含start，意为一个切分出来的数组是第一个元素，但是不能包含end，如果包含，那么k=end的时候，数组相当于没有切分，如果只想要最后一个元素作为一个单独的子数组，那么k应该等于end-1，这里需要注意一下

3. 代码：

```java
public class Solution {
    /**
     * @param A: An integer array
     * @return: An integer
     */
    public int stoneGame(int[] A) {
        // write your code here
        
        if(A == null || A.length == 0)
            return 0;
        
        int m = A.length;
        int[][] dp = new int[m][m];
        int[][] visited = new int[m][m];
        
        int[][] prefixSum = new int[m][m];
        for(int i=0; i<m; i++){
            prefixSum[i][i] = A[i];
            for(int j=i+1; j<m; j++){
                prefixSum[i][j] = prefixSum[i][j-1] + A[j];
            }
        }
        
        return search(A,dp,visited,prefixSum,0,m-1);
    }
    
    private int search(int[] A, int[][] dp, int[][] visited, int[][] prefixSum, int start, int end){
        
        if(visited[start][end] == 1){
            return dp[start][end];
        }
        if(start >= end){
            return 0;
        }
        if(start+1 == end){
            int temp = A[start]+A[end];
            visited[start][end] = 1;
            dp[start][end] = temp;
            return temp;
        }
        
        dp[start][end] = Integer.MAX_VALUE;
        for(int i=start; i<end; i++){
            dp[start][end] = Math.min(dp[start][end], search(A,dp,visited,prefixSum,start,i)+search(A,dp,visited,prefixSum,i+1,end)+prefixSum[start][end]);
        }
        visited[start][end] = 1;
        return dp[start][end];
    }
}
```

#### stone game变种题 leetcode 312. Burst Balloons

https://leetcode.com/problems/burst-balloons/

1. 题目：

   有一个数组，代表一排气球，每个元素代表每个气球有固定的分值，现在我们每次可以打爆一个气球，并获得相当于气球分值与他两侧气球的乘积(nums[i]*nums[i-1]*nums[i+1])的分值，如果某一侧或者两侧没有气球，那么该侧气球的分值按照1处理，并且打爆后，该气球左右两边的气球就变为相邻的气球，求打爆所有气球可以获得的最大分数

2. 思路：

   本题相较于上一题，多了一个条件，那就是打爆一个之后，两边的气球变成相邻的了，如果正面硬刚，这个限制条件的处理会有点麻烦，我们还是使用前面的思路，先定义dp[i][j]表示打爆从i到j的气球获得的最大分值，而总体的思路也是从最后往前推，即先考虑最后一个被打爆的气球，随后考虑倒数第二个被打爆的气球，直至初始状态（一个都没打爆）；接下来我们推到状态转移函数，对于一个区间dp[i][j]，我们可以按照上题的思路，用for循环遍历区间内所有下一次可能被打爆的气球，并使用递归求得最大的分数，填入dp矩阵，即可，方程可以大致理解为：

```
for(i from start to end):
   dp[start][end] = Math.max(dp[start][end], search(start,i-1)+search(i+1,end)+bonus)
```

   本题计算bonus（打爆气球的分值）的过程比较难以理解，即我们计算一个区间的结果时，bonus是被打爆的气球乘以哪两个气球的值？是气球两侧的元素吗？还是其他位置呢？本题我们考虑问题是从最后一个被打爆的气球开始，到倒数第二个，一直到倒数第nums.length个，也就是现实中第一个被打爆的气球，比如我们现在有一个区间[3,1,5,8]第，一步我们假设1最后被打爆，那么我们接下来处理的就是[3],[5,8]加上最后打爆1所产生的bonus，我们再从这里面挑选5作为下一个（倒数第二个）被打爆的气球，那么计算5的时候，他的bonus如何计算呢？是5*8*3吗？并不是，因为虽然我们第一个挑出去了1，但是实际上1是最后被打爆的，5是倒数第二个被打爆的，所以说5被打爆的时候，1还没有被打爆，但是其他的元素，3和8，其实已经被打爆了，也就是说我们已经挑选出去的元素其实在现实中是后于我们还没被处理的气球被打爆的，也就是说8或者3先被打爆，随后打爆5，最后打爆1，所以如果打爆5，他的左侧是最后被打爆的1，右侧的8已经被打爆，没有元素，所以右侧按照题意按1处理，bonus其实是1*5*1，总结起来其实是当前被打爆的气球的价值乘以区间外侧两端的那个元素，也就是nums[i]*nums[start-1]*nums[end+1]；这个结果产生是的原因是我们整个过程是倒序思考的，这也是区间类dp的惯用思路，因此会很绕，大家自己画个图，多加思考

   本题还有一个小的处理技巧，就是题目说了两端没有元素的话，按照1处理，如果正常写，需要判断左侧，右侧，或者两侧有没有元素，十分麻烦，我们新定义一个长2位的数组，在原数组左右两侧加一个1，中间copy原数组，然后处理范围改为从1到nums.length即可省略那些判断过程

3. 代码：

```java
class Solution {
    public int maxCoins(int[] nums) {
        if(nums == null || nums.length == 0)
            return 0;
        
        int m = nums.length;
        int[] newNums = new int[m+2];
        newNums[0] = 1;
        newNums[m+1] = 1;
        for(int i=0; i<m; i++){
            newNums[i+1] = nums[i];
        }
        int[][] dp = new int[m][m];
        int[][] visited = new int[m][m];
        for(int i=1; i<m+1; i++){
            dp[i-1][i-1] = newNums[i]*newNums[i-1]*newNums[i+1];
        }
        
        return search(0,m-1,dp,visited,newNums);
    }
    
    private int search(int start, int end, int[][] dp, int[][] visited, int[] nums){
        if(start > end)
            return 0;       
        if(visited[start][end] == 1)
            return dp[start][end];
        if(start == end){
            visited[start][end] = 1;
            return dp[start][end]; 
        }
        
        for(int i=start; i<=end; i++){
            int production = nums[i+1]*nums[start]*nums[end+2];
            dp[start][end] = Math.max(dp[start][end], search(start,i-1,dp,visited,nums)+search(i+1,end,dp,visited,nums)+production);
        }
        
        visited[start][end] = 1;
        return dp[start][end];
    }
}
```

#### 3. 三维区间dp leetcode 87. Scramble String

https://leetcode.com/problems/scramble-string/

1. 题目（不好理解，请打开网页看原题描述）：

   新定义一个scramble的关系：将一个字符串任意按顺序拆分看做一个二叉树状结构，将任意一个非叶结点的node的两个children结点的内容互换，即获得了一个string的sramble string。现在给予两个string，要求求出他们是否互为scramble

2. 思路：

   本题的第一个重点在于如何判断两个字符串是不是scramble的，因为题目中一个字符串可以被任意划分入树状结构内，例如great，我可以分为gr和eat，随后gr有两个子节点g和r，我swap他们，单词就变成了rgeat，所以我只要找出所有可切分的点，随后按长度切分两个string，并分别判断对应的两个子切分块是不是scramble就可以了，比如great和rgeat，我将他们分成gr+eat，rg+eat，随后分别比对，这样将问题划分为了一个递归问题。这种想法总的思路没错，但是细节出了问题，就是这种思路默认scramble是按序的，但是也可能存在rotate的可能，即我将root结点的两个子节点swap，great还是分成gr和eat，但是swap后变成了eatgr，这样的话其实是第一个字符串的前两个字符gr和第二个字符串的后两个字符的gr是互相scramble的；所以我们考虑两个字符串的时候要考虑两种情况：
   1. swap的不是根节点：那么大的顺序不会变，切分后按照同样的顺序（比如2+4对比2+4）比较即可
   2. swap的是根节点：那么整个字符串实际被rotate，对比的顺序变成了2+4和4+2，那么我们需要改变一下对比的顺序，让2和2对比，4和4对比，

   于是我们可以大概知道dp定义的方式：定义两个字符串的起点位置，随后定义对比的长度len，所以这应该是一个三维的dp，即dp[i][j][len]：string1从i开始，string2从j开始，比对一个长为len的子字符串是不是互相scramble的，而且有两种情况，rotate和不rotate的对比情况，两种只有有一个返回true即可。而对于是否是rotate，我们还是用之前的办法，遍历所有可能的切分位置，直至找到一个返回true的切分位置，或者所有切分位置都不满足最后返回false，dp推导函数可以概括为：

```
dp[i][j][len] = {for(k from 1 to len-1)
   (dp[i][j][k]&&dp[i+k][j+k][len-k]） ##顺序比对 || （dp[i][j+len-k][k] && dp[i+k][j][len-k]） ## rotate比对
}
```

   我们求解完所有的dp点位之后，返回dp[0][0][string.length()]即可

3. 代码：

```java
class Solution {
    public boolean isScramble(String s1, String s2) {
        if(s1.length() != s2.length())
            return false;
        if(s1.equals(s2))
            return true;
        
        int m = s1.length();
        boolean[][][] dp = new boolean[m][m][m+1];
        for(int i=0; i<m; i++){
            for(int j=0; j<m; j++){
                dp[i][j][1] = (s1.charAt(i) == s2.charAt(j));
            }
        }
        
        for(int len = 2; len<=m; len++){
            for(int i=0; i<m-len+1; i++){
                for(int j=0; j<m-len+1; j++){
                    for(int k=1; k<len; k++){
                        if((dp[i][j][k] && dp[i+k][j+k][len-k]) ||(dp[i][j+len-k][k] && dp[i+k][j][len-k]))
                            dp[i][j][len] = true;
                    }
                }
            }
        }
        
        return dp[0][0][m];
    }
}
```