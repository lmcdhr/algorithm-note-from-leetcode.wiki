## Data Structure II Hash & Heap
```
outline
1. hash的实现原理及性质：hash function， collision， rehashing
2. heap的原理及性质
3. 一些力扣栗子
```
### 1. Hash
#### 1. hash table, hash map与hash set
1. Hash Set: 实际是set，只存储key，只能查询是否存在某个数据
2. Hash table 与 Hash Map: 二者都存储key value pair，但是hash table是多线程安全，因此使用多线程访问的时候需要使用hash table
#### 2. Hash的实现原理：Hash Function
1. hash function的作用：将一个key转换为一个对应且无规律的0~capacity-1的数字
2. hash function的算法栗子：

![](https://s1.ax1x.com/2020/03/22/84YTmD.png)

3. 注意：因为hash function的算法复杂度是O(size of key)，而且hash table的插入，删除，查找操作必须要经过hash function，**因此不可以简单地认为hash的时间复杂度是O(1)**,这个需要由key的复杂程度确定，尤其是使用string作为key的时候
4. magic number 31：我们使用hash function时，经常每一位*31，这个31由经验而来，效率最好（太大影响速度，太小冲突太多）
#### 3. 冲突collision问题的解决办法
1. closed hashing：
     1. 冲突时，依次查找下一个位置，直至找到一个空的位置插入
     2. 缺点：当删除一个元素时，该位置会被标记为deleted，在查找时，遇到deleted会向下进行，但是这样会导致如果deleted过多，查找时可能只存在几个有效数据，但是有几千个deleted，而且每个deleted都要判断一次，造成步骤过多，浪费时间
     3. 因为上述缺点，因此closed hashing未被大量使用
2. open hashing：
     1. 冲突时，共用一个位置，但是由链表实现内部数据的连接，key所在的位置实际是一个dummy node，插入数据时，从头插入（越新的数据越靠近头）
     2. 缺点：由于链表的特性，过多数据积累与一个位置时，访问速度受限
#### 4. rehashing
1. 定义：当hash的size不够，无法满足数据的capacity时，进行的操作，将hash进行扩充
2. 实现：将size扩充一倍，类似于vector
3. 如何定义hash满了？（何时扩充？）：hash的饱和度：实际存储元素个数/总大小，当饱和度>= 0.1（经验值）,说明需要rehashing
4. 缺点： 需要for循环所有已有的位置，因此应该尽量避免rehash，所以我们使用hash的时候，应该根据我们的需求事先定义一个size，从而避免rehashing

### 2. Heap


