## Data Structure
```
### outline
1. array和linkedlist的介绍以及对比
2. 基本题型以及操作
3. 栗子
```

### 1. 介绍及对比
#### 1. array
1. 存储方式：
  
     内存中连续存储
2. 特点：
 
     查找快(O(1)),插入删除慢(O(n))；因为查找只需要下标查找，而插入时，插入删除点之后的数据全部需要移位

3. deque：

     阉割版的linkedlist，可以从头尾进行操作，但是存储方式仍是连续的，本质上仍是array，可以理解为强化查找，弱化插入删除的链表
#### 2. linkedlist
1. 存储方式：

     内存中分散存储，存储内容包括value和下一个node的地址
2. java中的存储方式：
    
     java中一切变量全部以object方式存储，虽然一个linkedlist的node，本身数据占四个字节（假设为int型），next的地址占4个字节，但是node这个object本身也占四个字节，这四个字节存储了node本身这个object的地址，因此shallow copy时，即使直接将一个node赋值给另外一个node，只改变了这个被赋值的node object的存储地址，并不改变链表本身的顺序结构以及数据；若要通过node之间的赋值改变一个node的内容，需要deep copy（简单理解为：java中，一个node的value以及next，与node变量本身的地址分开存储，value与next存于heap之中，而node变量存于stack，node变量所存储的地址指向value所在的地址）
 
     请看下面这个例子，第二次输出的时候，对node1只进行了shallow copy，所以其实改变的只是将node1本身所在的地址改变为了node2，内存中value为1的数据结点仍然存在，head所指向的node仍然是值为1的数据结点，所以输出结果跟第一次一样，仍然是1->2->3->null;

     ![](https://s2.ax1x.com/2020/02/22/3KyXdI.png)
3. 如何改变链表的值？

     1. 改变链表的值：直接复制node.value即可
     2. 改变结构：链表的结构由每一个node单元的next决定，因为next里面存储了其下一个node结点的地址，于是只有改变node.next才可以改变链表结构，单纯的给node赋值，只会在stack里生成一个临时的变量，并且该变量会在函数结束后被销毁
