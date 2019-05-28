因为周六和同学聚会的原因，没有参加周日的weekly contest。所以没有排名


后面为了提高`leetcode wiki`的质量，普通的水题就不做记录了。


## [1052. Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner/description/)
这题，我一度读错题意。其实是看反了`grumpy`数组的值。


> Today, the bookstore owner has a store open for customers.length minutes.  Every minute, some number of customers (customers[i]) enter the store, and all those customers leave after the end of that minute.

> On some minutes, the bookstore owner is grumpy.  If the bookstore owner is grumpy on the i-th minute, grumpy[i] = 1, otherwise grumpy[i] = 0.  When the bookstore owner is grumpy, the customers of that minute are not satisfied, otherwise they are satisfied.

> The bookstore owner knows a secret technique to keep themselves not grumpy for X minutes straight, but can only use it once.

> Return the maximum number of customers that can be satisfied throughout the day.

 

> Example 1:

> Input: customers = [1,0,1,2,1,1,7,5], grumpy = [0,1,0,1,0,1,0,1], X = 3
Output: 16
Explanation: The bookstore owner keeps themselves not grumpy for the last 3 minutes. 
The maximum number of customers that can be satisfied = 1 + 1 + 1 + 1 + 7 + 5 = 16.
 

> Note:

> 1 <= X <= customers.length == grumpy.length <= 20000
> 0 <= customers[i] <= 1000
> 0 <= grumpy[i] <= 1

题目翻译：
书店老板开店营业时长为 `customizer.length` 分钟。在每分钟都有`customers[i]`个顾客进店，并在1分钟后离开(在店时长就为1分钟)。
在某些时刻，书店老板的情绪是暴躁(grumpy)的。`grump[i]`表示店长的情绪状态。`grump[i] = 1`表示暴躁。 `grump[i] = 0`表示平和。
在平和情绪下接待顾客，能获得顾客好评。 店长还有一项技能，能控制自己的情绪在连续的`x`分钟内保持平和，但该技能只能使用一次。

请问，一天内该店最多能有多少个好评。


解题思路：
 1. 暴力解法，枚举`X`连续区间的起点和终点。计算`grump[i] = 0`下的进店人数
 2. 在解法1的基础上，我们注意到`X`区间的计算，有冗余计算。我们可以使用滑动窗口思想进行优化

时间复杂度为 O(N+X)

```C++
class Solution {
public:
    int maxSatisfied(vector<int>& c, vector<int>& g, int x) {
        int ans = 0, tmp = 0;
        for(int i = 0; i<g.size(); ++i) g[i] = !g[i];
        
        int buf = 0;
        for(int i=0;i<x;i++) buf += c[i];
        for(int i=x;i<c.size(); i++) tmp = tmp + c[i]*g[i];
        
        
        ans = tmp + buf;
        // happy = 1, angry = 0
        for(int i = 1; i<=c.size() - x; i++){
            g[i-1] = !g[i-1];
            buf -= g[i-1]*c[i-1];
            buf += c[i+x-1];
            tmp -= g[i+x-1]*c[i+x-1];
            
            ans = max(ans, buf + tmp);
        }
        
        
        return ans;
    }
};

```

## [1053. Previous Permutation With One Swap](https://leetcode.com/problems/previous-permutation-with-one-swap/description/)

TODO @guomiaoyou

## [1054. Distant Barcodes](https://leetcode.com/problems/distant-barcodes/description/)

> In a warehouse, there is a row of barcodes, where the i-th barcode is barcodes[i].

> Rearrange the barcodes so that no two adjacent barcodes are equal.  You may return any answer, and it is guaranteed an answer exists.

> Note:

> 1 <= barcodes.length <= 10000

> 1 <= barcodes[i] <= 10000

题目翻译：
给定一个数组，调整数组内的元素顺序使相邻的元素不相等。 测试集数据保证有解。

解题思路：
首先按照元素个数进行统计，然后依次取当前个数最多的元素和当前个数第多次的元素进行 挨个放置。基本模拟实现即可。

```C++
class Solution {
public:
    vector<int> rearrangeBarcodes(vector<int>& barcodes) {
        vector<int> ans;
        unordered_map<int,int> mp;
        vector<pair<int,int>> buck;
        for(auto b : barcodes){
            if(mp.find(b) == mp.end()){
                buck.push_back({b,1});
                mp[b] = buck.size() - 1;
                continue;
            }
            buck[mp[b]].second++;
        }
        
        auto cmp = [](const pair<int,int> lhs, const pair<int,int> rhs){
            if(lhs.second == rhs.second) return lhs.first > rhs.first;
            return lhs.second < rhs.second;
        };
        
        priority_queue<pair<int, int>, vector<pair<int,int>>, decltype(cmp)> q(cmp);
        for(auto val : buck) q.push(val);
        
        
        while(!q.empty()){
            auto fir = q.top();
            q.pop();
            ans.push_back(fir.first);
            fir.second--;
            
            if(!q.empty()){
                auto sec = q.top();
                q.pop();
                ans.push_back(sec.first);
                sec.second--;
                if(sec.second > 0) q.push(sec);
            }
            
            if(fir.second > 0) q.push(fir);
        }
        
        return ans;
    }
};
```

