### outline
1. 要点
2. 栗子（leetcode）
3. 面试例题
### 1. 要点
#### 1. while循环退出条件：lo+1<start
为什么不用lo<start? ：

使用+1可以避免死循环（在last position类似题型中，例：[1,1] target:1）,但是这个判断条件会导致最后lo与start不重合，所以需要循环外一次额外的判断；两者的时间复杂度同为logn，但是实际操作时，可能lo<start的写法更快，但是更容易出错，+1的写法比较万能
#### 2. mid=lo+(hi-lo)/2
老生常谈的问题，防止溢出
#### 3. while循环内部if语句的判断条件如何得出？
二分法的if语句最大的作用是缩小搜索范围，即一次缩小一半，而且二分法的题型无非以下三种，判断出题型之后，可以根据题型内容得知如何缩小范围，从而得出if语句的判断条件
1. 全sort数列找上下界问题：类似栗子中的第一类，数列是完全排序的，仅做一些简单变换（比如153中，将数列rotate一下），这类问题一般让你寻找最大最小值，或者某个元素所在位置范围，因此应该使用lo和hi指针指向的元素与target比对，来缩小范围
2. 抽象分类问题（OOXX问题）：并不是简单地数列排序，而是整个数列或者数据可以分类为两种不同的类型，类似于278find bad version中，good为O，bad为X，这种题型关键在于找到X与O的分界点，根据分界点条件来找到缩小范围的if语句
3. 自己寻找条件：比如大山峰值题，需要用mid和mid+1两个点的值来确定mid所在位置，从而缩小范围，而非用lo和hi指针的值对比（这类题需要确定是否可以用二分，比如大山类型题中如果有相等数值，则无法用二分，只能用for循环，例如极端情况：所有数值全相同）
### 2. 栗子：
1. 基础二分类（上下界找元素）34（上&下），278（下），702（未知大小数列），153（数列扭转类），154（未完成）
2. 变种题：852（大山峰值题，162），
#### 1. leetcode34. Find First and Last Position of Element in Sorted Array
1. 题目：给予一个数列，查找某一个值在数列中的起始和终止位置，并返回两个坐标，如果未出现，返回[-1,-1]
```
example:
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
```
2. 思路及注意事项：
    1. 使用两次二分法分别找上下界，找下界的时候判断条件为：如果mid所在的元素恰好为target，则hi置为mid，继续向下查找，直至跳出while循环，此时lo和hi指针相邻，且至少有一个指针指向的元素是target，这时先从lo指针开始判断，如果lo指针指向target，则下界便是lo，如果lo指针不指向target，则hi指针所在位置是下界（顺序不能错，找下界必须先判断lo指针！）
    2. 找上界之前，先把lo指针置为下界（节省时间，不置也不会错），hi指针也指向vector末尾，二分法判断条件与找下界相反，且跳出循环后的判断顺序也相反（先判断hi，再判断lo）
    3. 这道题是典型的while循环判断条件使用+1优于不使用的，不使用+1在找last position（上界）会带来死循环的问题。
3. 代码：
```C++
class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        int lo=0;
        int hi=nums.size()-1;
        vector<int> res(2,-1);
        if(hi==-1)
            return res;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(nums[mid]>=target)
                hi=mid;
            else
                lo=mid;
        }
        if(nums[lo]==target)
            res[0]=lo;
        else if(nums[hi]==target)
            res[0]=hi;
        else
            return res;
        lo=res[0];
        hi=nums.size()-1;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(nums[mid]<=target)
                lo=mid;
            else 
                hi=mid;
        }
        if(nums[hi]==target)
            res[1]=hi;
        else if(nums[lo]==target)
            res[1]=lo;
        return res;
    }
};
```
#### 2. leetcode 702. Search in a Sorted Array of Unknown Size
1. 题目，给予一个未知大小的升序数列，查找target元素所在位置，给予一个内置函数get，如果超出范围，get函数返回int max，如果未超出，函数返回当前位置的值
2. 思路及注意事项：
     1. 本题最大问题在于数列大小位置，因此需要首先解决二分法上界的问题，这里使用exponential backoff的思想，从第一个元素开始依次与target对比，如果小于target，则指针乘2，这样可以在logn时间内到达一个比target元素大的位置（代码中的小设计也可以直接一个while循环到底而不用检验第一个和第二个元素是否为target）
     2. 找到上界之后开始使用二分法查找位置
3. 代码
```C++
// Forward declaration of ArrayReader class.
class ArrayReader;

class Solution {
public:
    int search(const ArrayReader& reader, int target) {
        int lo=0;
        int hi=1;
        while(reader.get(hi-1)<target)
            hi*=2;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(reader.get(mid)==target)
                return mid;
            else if(reader.get(mid)<target)
                lo=mid;
            else
                hi=mid;
        }
        if(reader.get(lo)==target)
            return lo;
        else if(reader.get(hi)==target)
            return hi;
        else
            return -1;
    }
};
```
#### 3. leetcode 852：Peak Index in a Mountain Array
1. 题目：给予一个数列，数列中的值先升序，到达顶点（最大值）后再降序（在数轴上形状像山），找出这个顶点的下标
```
example：
Input: [0,2,1,0]
Output: 1
```
2. 思路及注意事项：
    1. 有序数列找值，于是联想到二分法，这道题的难点在于经典二分法是用中值与lo，hi值比较，这道题为了找顶点，顶点的性质是比顶点左侧右侧的值都大，所以这道题应该用顶点左侧或者右侧的值而非lo和hi所在得值作比较，思考清楚这点，问题便迎刃而解
3. 代码：
```C++
class Solution {
public:
    int peakIndexInMountainArray(vector<int>& A) {
        int lo=0;
        int hi=A.size()-1;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(A[mid]<A[mid+1])
                lo=mid;
            else
                hi=mid;
        }
        return A[lo]>A[hi]?lo:hi;
    }
};
```