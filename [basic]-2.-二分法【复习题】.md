#### 复习题：154，81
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
2. 变种题：852（大山峰值题，162），33（扭转数列找值）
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
#### 3.leetcode 33. Search in Rotated Sorted Array
1. 题目：给予一个扭转(rotated)数列，寻找一个target值所在位置，如果没有，返回-1
2. 思路：
    1. 思路1（第一次所采用的）：通过二分法找到扭转点（方法与找扭转数列最小值相同），之后根据坐标转换（+rot再与数列长度取余（x_real=(x+rot)%n），实质是将数列在O（1）的时间扭转回正常sorted array）做二分，找到位置。这种方法比较直接，但是坐标转换当时花了一些功夫来推导，而且运行效率一般，虽然时间复杂度仍是log
    2. 思路2：
         1. 一步二分法，先通过与lo值比大小判断出在左半数列还是右半上（在左半边时，lo指针到mid指针部分的数列是全部排列好的，而如果是右半部分，我们不知道rot点的位置，因此两者需要分开来做if语句）
         2. 接下来根据mid值与target值分类讨论：
              1. 已知mid在左半边，如果>target,则有两种可能：target在左半边mid的左侧，或在右半边；我们可以根据lo值与target的大小来判断到底在哪一边：
                    1. 如果target<lo，则说明在右半边，我们舍弃mid左侧，使lo=mid
                    2. 如果target>lo，这说明在左半边mid的左侧，我们舍弃mid右侧部分，使hi=mid
              2. 已知mid在左半边，如果<target,说明target在左半边mid右侧，于是我们舍弃mid左半边，使lo=mid
              3. 已知mid在右半边，如果>target，说明target在右半边mid左侧，于是我们舍弃mid右侧，使hi=mid
              4. 已知mid在右半边，如果<target，说明target在左半边或者在右半边mid右侧，推导方法与之前相同，我们继续使用hi与target进行大小比较从而确定位置：
                    1. 如果target>hi，则说明在左半边，于是舍弃mid右侧，使hi=mid
                    2. 如果target<hi，则说明在右半边mid右侧，于是舍弃mid左侧，使lo=mid
         3. 随后检验lo和hi是否为target，不是则返回-1
         4. 这种方法复杂度与之前相同，但是运行更快速，因为只进行一次二分，而第一种办法是两次二分      
3. 代码：
    1. 思路1：
```C++
class Solution {
public:
    int search(vector<int>& nums, int target) {
        if(nums.size()==0)
            return -1;
        int lo=0;
        int hi=nums.size()-1;
        int rot=0;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(nums[mid]>nums[hi])
                lo=mid;
            else if(nums[mid]<=nums[hi])
                hi=mid;
        }
        if(nums[lo]>nums[hi])
            rot=hi;
        int n=nums.size();
        lo=0;
        hi=n-1;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            int mid_real=(mid+rot)%n;
            if(nums[mid_real]==target)
                return mid_real;
            else if(nums[mid_real]>target)
                hi=mid;
            else
                lo=mid;
        }
        if(nums[(lo+rot)%n]==target)
            return (lo+rot)%n;
        if(nums[(hi+rot)%n]==target)
            return (hi+rot)%n;
        return -1;
    }
};       
```
     2. 思路2：
```C++
class Solution {
public:
    int search(vector<int>& nums, int target) {
        if(nums.size()==0)
            return -1;
        int lo=0;
        int hi=nums.size()-1;
        while(lo+1<hi)
        {
            int mid=lo+(hi-lo)/2;
            if(nums[mid]==target)
            {
                return mid;
            }
            if(nums[mid]>nums[lo])
            {
                if(nums[mid]>target)
                {
                    if(nums[lo]>target)
                        lo=mid;
                    else
                        hi=mid;
                }
                else
                    lo=mid;
            }
            else
            {
                if(nums[mid]>target)
                    hi=mid;
                else if(nums[hi]<target)
                    hi=mid;
                else
                    lo=mid;
            }
        }
        if(nums[lo]==target)
            return lo;
        if(nums[hi]==target)
            return hi;
        return -1;
    }
};
```
 