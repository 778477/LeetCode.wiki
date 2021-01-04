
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


## 1713. Minimum Operations to Make a Subsequence