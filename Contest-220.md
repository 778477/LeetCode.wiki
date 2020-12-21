
|Rank|Score|time|Q1|Q2|Q3|Q4|
|:-|:-|:-|:-|:-|:-|:-|
|1119/3690|7|0:46:46|0:08:18|0:46:46|-|-|


分数和排名双双下跌。。惨惨。

比赛的时候卡题比较严重：
题二，是滑动窗口，一眼就看出了结果写了半天写不对。浪费了比较多的时间
题三，是比较裸的DP。状态转移是 `dp[i+j] = max(dp[i+j], dp[i] + nums[i+j]) (0 < j <= k)`。 k的数据规模比较大，需要优化一下。按照DP的写法提交是会超时的。
题四，看了没啥想法。。

## 1694. 重新格式化电话号码

解题思路：直接模拟

```C++
class Solution {
public:
    string reformatNumber(string number) {
        vector<char> t;
        for (int i = 0; i < number.length(); i++) {
            if (number[i] != ' ' && number[i] != '-') {
                t.push_back(number[i]);
            }
        }
        
        string ans = "";
        int i = 0;
        while (i < t.size()) {
            string tmp = "";
            if (i + 2 == t.size() || i + 4 == t.size()) {
                tmp += string(1, t[i]);
                tmp += string(1, t[i+1]);
                i += 2;
            } else {
                tmp += string(1, t[i]);
                tmp += string(1, t[i+1]);
                tmp += string(1, t[i+2]);
                i += 3;
            }
            
            if (!ans.empty()) {
                ans += "-";
            }
            ans += tmp;
        }
        return ans;
    }
};
```

## 1695. 删除子数组的最大得分

解题思路：维护一个没有重复元素的滑动窗口，则滑动窗口的最大和就是答案。


```C++
class Solution {
public:
    int maximumUniqueSubarray(vector<int>& nums) {
        int ans = 0;
        int l = -1;
        int r = -1;
        int n = nums.size();
        vector<int> count(10001, 0);
        int tmp = 0;
        while (r < n) {
            while (r + 1 < n && count[nums[r+1]] == 0) {
                tmp += nums[r+1];
                count[nums[r+1]]++;
                ++r;
            }
            ans = max(ans, tmp);
            // cout<<l<<","<<r<<" = "<<ans<<endl;
            if (r + 1 == n) break;
            while (nums[l + 1] != nums[r + 1]) {
                tmp -= nums[l + 1];
                count[nums[l + 1]]--;
                l += 1;
            }
            tmp -= nums[l+1];
            count[nums[l+1]]--;
            l += 1;
            // cout<<l<<","<<r<<" = "<<ans<<endl;
        }
        return ans;
    }
};
```

## 1696. 跳跃游戏 VI

按照动态规划实现的话，是会超时的。时间复杂度是O(n^2)，k最大可以为n

解题思路：
我们发现dp[j]的最优值取自max(dp[j-1]...dp[j-k])。即我们维护一个maxQueue结构，可以支持快速获取当前队列中的最大值

```C++
class MaxQueue {
    deque<int> dq;
    queue<int> q;
public:
    int maxVal() {
        return dq.front();
    }

    void push(int val) {
        q.push(val);
        while (!dq.empty() && dq.back() < val) dq.pop_back();
        dq.push_back(val);
    }

    void pop() {
        int val = q.front();
        q.pop();
        if (dq.front() == val) dq.pop_front();
    }

    int size() {
        return q.size();
    }

    bool empty() {
        return this.size() == 0;
    }
};


class Solution {
public:
    int maxResult(vector<int>& nums, int k) {
        int n = nums.size();
        MaxQueue mq;
        vector<int> dp(n, 0);
        dp[0] = nums[0];
        mq.push(dp[0]);
        for (int i = 1; i < n; i++) {
            if (mq.size() > k) mq.pop();
            dp[i] = nums[i] + mq.maxVal(); 
            mq.push(dp[i]);
        }

        return dp[n-1];
    }
};
```

## 1697. 检查边长度限制的路径是否存在

看了别人的题解，才醒悟： 这里如果按照给出的query顺序去检索的，我们不能找到一个很好的构图算法。
比如如果我们一开始预处理到点到点的最短距离(佛洛依德算法) n^3，不可接受。如果我们每次按照最短路算法去看是否符合基本也是不可接受的，n^2。

解题思路：
我们可以按照query的limit进行排序和 图-边的cost进行排序 预处理(nlogn)

然后，进行"逐步的"加边构图。去查询点-点的距离是否符合查询限制要求。 并查集处理(O1)


* 注意排序的lamba 传参类型，添加引用和不添加引用效果差很多。不添加引用会导致超时

```C++
class Solution {
public:
    int find(vector<int>& fa, int p) {
        return fa[p] == p ? fa[p] : (fa[p] = find(fa, fa[p]));
    }
    
    void merge(vector<int>&fa, int p, int q) {
        int u = find(fa, p), v = find(fa, q);
        if (u == v) return ;
        fa[u] = v;
    }
    
    vector<bool> distanceLimitedPathsExist(int n, vector<vector<int>>& E, vector<vector<int>>& Q) {
        vector<int> fa(n, 0);
        iota(fa.begin(), fa.end(), 0);
            
        sort(E.begin(), E.end(), [&](const auto& lhs, const auto& rhs){
            return lhs[2] < rhs[2];
        });
        for (int i = 0; i < Q.size(); i++) Q[i].push_back(i);
        
        sort(Q.begin(), Q.end(), [&](const auto& lhs, const auto& rhs){
            return lhs[2] < rhs[2];
        });
        
        int idx = 0;
        vector<bool> ans(Q.size(), false);
        for (auto q : Q) {
            while (idx < E.size() && E[idx][2] < q[2]) {
                merge(fa, E[idx][0], E[idx][1]);
                ++idx;
            }
            
            int u = find(fa, q[0]);
            int v = find(fa, q[1]);
            ans[q[3]] = u == v;
        }
        return ans;
    }
};
```