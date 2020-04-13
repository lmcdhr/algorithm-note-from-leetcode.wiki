## Data Structure III

## 1. Union Find

### 1. 基本原理及实现
1. 解决的问题： 

     根据数据的等级关系，来解决数据查询合并的问题，或者说，查询数据是否在一个集合中
2. 实现：

     每一个数据都有一个上级（father），我们只需要记录每个数据及其father，通过while循环逐层查找，直到一个数据的father就是他自己为止

### 2. find函数
1. 功能：查找一个结点的最终father结点
2. 模板1：有路径压缩
```java
    public int find(int target){
        if(father[target] == target){
            return target;
        }
        return father[target] = find(father[target]);
    }
```
3. 模板2：无路径压缩
```java
    public int find(int target){
        if(father[target] == target){
            return target;
        }
        return find(father[target]);
    }
```
4. 二者区别：
    1. 二者唯一的区别在于向下查找时，是否会通过递归给当前查找到的结点赋值，第一种会讲所有子节点的father更新为最终的father，而第二个只会找到father，而不会更新中间的结点
    2. 无路径压缩，find函数再次查找的时候时间复杂度为O(n),因为需要从头找到尾，而路径压缩完毕后，直接就可以找到father了,但是修改只需要更改终极father即可，复杂度O(1)
    3. 使用路径压缩，find函数时间复杂度在第一次之后，相同路径上的点查找都变为O(1)，但是如果需要修改，时间是O(n)
5. 时间复杂度：

    严格意义来说，路径压缩之后的find时间复杂度是log*n（不是logn，请自行google），但是我们在日常工作中认为是O(1)

### 3. union函数
1. 功能：将两个点合并（通过设置father连接到一起）
2. 代码：
```
    public void union(int a, int b){
        int root_a = find(a);
        int root_b = find(b);
        if(root_a != root_b) father[root_a] = root_b;
    }
```
3. 一点说明

     关于最后一句的设置顺序，没有严格要求，设置谁是father都可以