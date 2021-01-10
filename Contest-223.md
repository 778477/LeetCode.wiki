|rank|score|time|Q1|Q2|Q3|Q4
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|402|12|0:45:11|0:03:00|0:06:46|0:40:11|-|

402/3870 = 0.10

## 5650. 执行交换操作后的最小汉明距离

按照并查集合并 `allowSwaps`里的数据，相当于把数据分堆，同一堆的数据可以任意交换下标。

```C++
class Solution {
public:
    int find(vector<int>& fa, int p) {
        return fa[p] == p ? fa[p] : fa[p] = find(fa, fa[p]);
    }
    void merge(vector<int>& fa, int p, int q) {
        int pp = find(fa, p);
        int qq = find(fa, q);
        if (pp == qq) return ;
        if (pp < qq) {
            fa[qq] = pp;
        } else {
            fa[pp] = qq;
        }
    }
    int minimumHammingDistance(vector<int>& source, vector<int>& target, vector<vector<int>>& allowedSwaps) {
        int n = source.size();
        vector<int> fa(n, 0);
        for (int i = 0; i < n; i++) fa[i] = i;
        
        for (vector<int>& allow : allowedSwaps) {
            merge(fa, allow[0], allow[1]);
        }
        unordered_map<int, vector<int>> s;
        unordered_map<int, vector<int>> t;
        for (int i = 0; i < n; i++) {
            int j = find(fa, i);
            s[j].push_back(source[i]);
            t[j].push_back(target[i]);
        }
        int ans = 0;
        
        for (auto& it : s) {
            vector<int> a = it.second;
            vector<int> b = t[it.first];
            unordered_map<int, int> cnt;
            for (int i : a) ++cnt[i];
            
            for (int i : b) {
                if (cnt[i] > 0) {
                    --cnt[i];
                } else {
                    ++ans;
                }
            }
        }
        
        return ans;
    }
};
```


## 5639. 完成所有工作的最短时间
一开始错看数据规模了，以为 0<k<12。 jobs.size()最大有10的7次方。
结果仔细一看是size和k都是小于等于12的。


这里，我们可以用状态压缩来"暴力枚举"每项工作的分配。

我们定义dp[j][i]为安排j个员工进行i项工作的最短时间：则有

`dp[j][i] = min(dp[j][i], max(dp[j-1][i ^ subMask], cost[subMask]))`

subMask为i的子集，我们在j-1的基础上新增一员工。让其负责subMask子集工作。所以当前最大的 最短时间为`max(dp[j-1][i^subMask], cost[subMask])`


```C++
class Solution {
public:
    int minimumTimeRequired(vector<int>& jobs, int k) {
        int n = jobs.size();
        vector<int> cost(1<<n, 0);
        for (int i = 0; i < 1<<n; i++) {
            for (int j = 0; j < n; j++) {
                if (i&(1<<j)) cost[i] += jobs[j];
            }
        }
        
        vector<vector<int>> dp(k, vector<int>(1<<n, 0));
        for (int i = 0; i < 1<<n; i++) dp[0][i] = cost[i];
        for (int i = 1; i < k; i++) {
            for (int j = 0; j < 1<<n; j++) {
                dp[i][j] = dp[i-1][j];
                for (int mask = j; mask; mask = (mask - 1) & j) {
                    dp[i][j] = min(dp[i][j], max(dp[i-1][j ^ mask], cost[mask]));
                }
            }
        }
        return dp[k - 1][(1<<n) - 1];
    }
};
```
