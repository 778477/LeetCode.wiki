
|rank|score|time|Q1|Q2|Q3|Q4|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|561/3117|7|0:49:09|05:21|0:34:09|-|-|


后续再维护rate比例来细看每场比赛的表现：`17.9%`。

## 1711. Count Good Meals

模拟，时间负责度为21*O(N)

```C++
class Solution {
public:
    int countPairs(vector<int>& d) {
        unordered_map<int, int> cnt;
        for (int i : d) ++cnt[i];
        constexpr int MOD = 1e9 + 7;
        long long ans = 0;
        for (auto item : cnt) {
            int v = item.first;
            int n = item.second;
            for (int mask = 0; mask <= 22; ++mask) {
                if ((1<<mask) - v == v) {
                    ans = ans + ((long long)n*(n-1))/2;
                } else if (cnt.find((1<<mask) - v) != cnt.end() && v > ((1<<mask) - v)) {
                    ans = ans + ((long long)cnt[(1<<mask) - v] * n);
                }
            }
        } 
        return ans % MOD;
    }
};
```

## 1712. Ways to Split Array Into Three Subarrays

由于数据规模N=5w，算法的时间复杂度不能超过NlogN级别。所以使用朴素的枚举方式是会超时的。
进而，我们需要思考🤔，如果在logN的复杂度下找到mid和right的区间。


首先，我们可以O(n)预处理一遍数据，使用前缀和的方式。这样我们可以很快的得到子数组和。

枚举left。

猜想一个合理的切分，如果此时leftSum = a。

则我们的minMid至少需要2a。也就是我们需要查找2a的index作为mid的起始下标。

思考我们的rightSum至少是(Sum - a)/2，这样rightSum >= midSum。 则我们的maxMid至少是(Sum - a) / 2 + a。也就是我们需要查找(Sum - a) / 2 + a作为mid的终止下标。

在minMid-maxMid区间所构成的答案均满足 left <= mid <= right


```
         maxMid
       /         \
|-----|-----|----|--------|
\    / \    /
 left   minMid
```

使用lower_bound和upper_bound可以在有序数列中进行二分查找，效率正好是logN。


```C++
class Solution {
public:
    int waysToSplit(vector<int>& nums) {
        constexpr int MOD = 1e9 + 7;
        long long ans = 0;
        vector<int> pre(nums.size(), 0);
        pre[0] = nums[0];
        for (int i = 1; i < nums.size(); i++) pre[i] = pre[i-1] + nums[i];

        for (int i = 0; i < nums.size(); i++) {
            if (pre[i] > pre[nums.size() - 1] / 3) break;
            int mid = 2*pre[i];
            int right = (pre[nums.size() - 1] - pre[i]) / 2 + pre[i];
            auto iter = lower_bound(pre.begin() + i, pre.end(), mid);
            if (iter - pre.begin() == i) ++iter;
            auto jter = upper_bound(iter, pre.end(), right);
            if (jter - pre.begin() == pre.size()) --jter;
            if (jter - iter > 0) ans = ans + (jter - iter);
            if (ans > MOD) ans -= MOD;
        }
        return ans;
    }
};
```

## 1713. Minimum Operations to Make a Subsequence