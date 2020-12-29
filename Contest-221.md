|rank|score|time|Q1|Q2|Q3|Q4|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|380 / 3397|12|1:08:01|0:03:23|0:26:30(2)|0:53:01(1)|

## 1704. 判断字符串的两半是否相似

水题，直接模拟。 后面不展开介绍easy的题目了。
```C++
class Solution {
public:
    bool halvesAreAlike(string s) {
        int a = 0;
        int b = 0;
        
        for (int i = 0; i < s.length() / 2; i++) {
            if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i' || s[i] == 'o' || s[i] == 'u' ||
               s[i] == 'A' || s[i] == 'E' || s[i] == 'I' || s[i] == 'O' || s[i] == 'U') ++a;
        }
        
        for (int i = s.length()/2; i < s.length(); i++) {
            if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i' || s[i] == 'o' || s[i] == 'u' ||
               s[i] == 'A' || s[i] == 'E' || s[i] == 'I' || s[i] == 'O' || s[i] == 'U') ++b;
        }
        return a == b;
    }
};
```

## 1705. 吃苹果的最大数目

一种贪心思想：当天优先吃掉将要腐烂的苹果，即我们需要按照腐烂顺序来维护采摘来的苹果。这里我们使用priority_queue优先队列来维护即可

```C++
class Solution {
public:
    int eatenApples(vector<int>& apples, vector<int>& days) {
        int ans = 0;
        auto cmp = [](const auto& lhs, const auto& rhs) {
            return lhs.first > rhs.first;
        };
        priority_queue<pair<int, int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
        for (int i = 1; i <= apples.size(); i++) {
            while (!pq.empty() && pq.top().first < i) pq.pop();
            if (apples[i-1] > 0) pq.push({i + days[i-1] - 1, apples[i-1]});
            if (pq.empty()) continue;
            auto cur = pq.top();
            pq.pop();
            ans += 1;
            if (cur.second - 1 > 0) pq.push({cur.first, cur.second - 1});
        }
        int d = days.size() + 1;
        while (!pq.empty()) {
            while (!pq.empty() && pq.top().first < d) pq.pop();
            
            if (!pq.empty()) {
                auto cur = pq.top();
                pq.pop();
                ans += 1;
                if (cur.second - 1 > 0) pq.push({cur.first, cur.second - 1});
                ++d;
            }
        }
        
        return ans;
    }
};
```

## 1706. 球会落何处
直接模拟。

```C++
class Solution {
public:
    int n, m;
    int dfs(int row, int col, vector<vector<int>>& grid) {
        if (col == 0 && grid[row][col] == -1) return -1;
        if (col == m - 1 && grid[row][col] == 1) return -1;
        
        if (row == n-1) {
            if (grid[row][col] == -1) {
                if (grid[row][col - 1] == 1) return -1;
                return col-1;
            } else {
                if (grid[row][col + 1] == -1) return -1;
                return col+1;
            }
        }
        
        if (grid[row][col] == 1) {
            if (grid[row][col+1] == -1) return -1;
            return dfs(row+1, col+1, grid);
        } else {
            if (grid[row][col-1] == 1) return -1;
            return dfs(row+1,col-1, grid);
        }
    }
    vector<int> findBall(vector<vector<int>>& grid) {
        
        n = grid.size();
        m = grid[0].size();
        vector<int> ans(m, -1);
        for (int i = 0; i < m; i++) {
            ans[i] = dfs(0, i, grid);
        }
        return ans;
    }
};
```

## 1707. 与数组中元素的最大异或值

按照高位到低位的二进制构建字典树。这里的贪心逻辑是：根据异或的性质，我们期望找到和query高位到低位相反的数字并满足 小于等于m，使得异或结果值最大。

```C++
typedef struct TrieNode {
    TrieNode *nodes[2]{};
    int mn,val;
    TrieNode() {
        mn = INT_MAX;
        val = -1;
        nodes[0] = nodes[1] = nullptr;
    }
}TrieNode;

class Solution {
public:
    TrieNode *root;
    vector<int> maximizeXor(vector<int>& nums, vector<vector<int>>& queries) {
        root = new TrieNode();

        for (int num : nums) {
            TrieNode *cur = root;
            for (int mask = 31; mask > -1; --mask) {
                if (!cur->nodes[(num>>mask)&0x01]) cur->nodes[(num>>mask)&0x01] = new TrieNode();
                cur = cur->nodes[(num>>mask)&0x01];
                cur->mn = min(cur->mn, num);
            }
            root->mn = min(root->mn, num);
            cur->val = num;
        }

        vector<int> result = vector<int>(queries.size(), -1);
        for (int i = 0; i < queries.size(); i++) {
            int x = queries[i][0];
            int m = queries[i][1];
            TrieNode *cur = root;
            for (int mask = 31; mask > -1 ; --mask) {
                if (cur->nodes[1-(x>>mask)&0x01] && cur->nodes[1-(x>>mask)&0x01]->mn <= m) {
                    cur = cur->nodes[1-(x>>mask)&0x01];
                } else if (cur->nodes[(x>>mask)&0x01] && cur->nodes[(x>>mask)&0x01]->mn <= m) {
                    cur = cur->nodes[(x>>mask)&0x01];
                } else {
                    break;
                }
                if (cur->val != -1) {
                    result[i] = max(result[i], cur->val ^ x);
                }
            }
        }

        return result;
    }
};
```