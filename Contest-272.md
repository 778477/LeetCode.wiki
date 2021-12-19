|Rank|Score|T1|T2|T3|T4|
|:-|:-|:-|:-|:-|:-|
|694/4697|18|0:01:54|0:05:23|0:15:13(1)|1:08:21(2)|

rate: 694 / 4697 = 0.14

T1 和 T2纯模拟水题。


 ## [5958. 股票平滑下跌阶段的数目](https://leetcode-cn.com/contest/weekly-contest-272/problems/number-of-smooth-descent-periods-of-a-stock/)


T3 观察规律：一个连续的下滑阶段的总数目就是等差数列求和。所以问题可以分解为有几个连续平滑阶段。然后针对具体平滑阶段公式求和

**注意数据范围，中间使用int计算会爆int32**

```C++
class Solution {
public:
    void count(int n, long long& result) {
        result += (long long)(n + 1)*(long long)n / 2;
    }
    long long getDescentPeriods(vector<int>& prices) {
        const int n = prices.size();
        vector<int> dp(n, 0);
        dp[0] = 1;
        long long result = 0;
        for (int i = 1; i < n; i++) {
            if (prices[i - 1] - prices[i] == 1) {
                dp[i] = dp[i - 1] + 1;
            } else {
                count(dp[i - 1], result);
                dp[i] = 1;
            }
        }
        
        count(dp[n - 1], result);
        return result;
    }
};
```


## [5959. 使数组 K 递增的最少操作次数](https://leetcode-cn.com/contest/weekly-contest-272/problems/minimum-operations-to-make-the-array-k-increasing/)


T4，可以先进行划分为K个数组。数组之间互不干扰。

我们需要保证各个数组是非递减的。

问题可以**转化为求各个数组的最长递增子序列(LIS)问题**。 

`result = count(arr) - LIS(arr)`

最少操作数 = 数组长度 - 数组的最长递增子序列长度

使用multiset支持重复元素。注意删除针对迭代器删除


```C++
class Solution {
public:
    int kIncreasing(vector<int>& arr, int k) {
        int result = 0;
        for (int i = 0; i < k; i++) {
            multiset<int, less_equal<int>> ms;
            ms.insert(arr[i]);
            int j = i;
            int count = 1;
            while (j + k < arr.size()) {
                auto it = ms.lower_bound(arr[j + k]);
                if (it != ms.end()) ms.erase(it);
                ms.insert(arr[j + k]);
                count += 1;
                j += k;
            }
            result += (count - ms.size());
        }
        return result;
    }
};

// 输入：
// [12,6,12,6,14,2,13,17,3,8,11,7,4,11,18,8,8,3]
// 1
// 输出：
// 13
// 预期：
// 12
```