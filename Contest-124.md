## [993. Cousins in Binary Tree](https://leetcode.com/contest/weekly-contest-124/problems/cousins-in-binary-tree/)

简单数深度遍历 + 哈希父节点

```
103 / 103 test cases passed.
Status: Accepted
Runtime: 12 ms
Memory Usage: 13.6 MB
```

```
class Solution {
public:
    map<int,int> p;
    void dfs(TreeNode* root, int d, const int val, int& deep){
        if(deep != -1) return ;
            
        if(root->val == val){
            deep = d;
            return ;
        }
        
        if(root->left){
            p[root->left->val] = root->val;
            dfs(root->left, d+1, val, deep);
        }
        
        if(root->right){
            p[root->right->val] = root->val;
            dfs(root->right, d+1, val, deep);
        }
    }
    
    bool isCousins(TreeNode* root, int x, int y) {
        int xd = -1, yd = -1;
        dfs(root, 0, x, xd);
        dfs(root, 0, y, yd);
        
        return xd == yd && p[x] != p[y];
    }
};
```

## [994. Rotting Oranges](https://leetcode.com/contest/weekly-contest-124/problems/rotting-oranges/)

bfs。初始化时刻，将值为2的节点全部放入队列中。之后的每一秒将队列中的节点都取出，用以更新四周的节点。

```
303 / 303 test cases passed.
Status: Accepted
Runtime: 12 ms
Memory Usage: 11 MB
```

```
class Solution {
public:
    const int dir[4][2] = {{0,1},{1,0},{-1,0},{0,-1}};
    int orangesRotting(vector<vector<int>>& grid) {
        //vector<vector<int>> vis(11,vector<bool>(11, false));
        int cnt = 0;
        queue<pair<int,int>> q;
        for(auto i=0;i<grid.size();++i){
            for(auto j=0;j<grid[i].size();++j){
                if(grid[i][j] == 2){
                    q.push(make_pair(i,j));
                }
                
                if(grid[i][j] == 1){
                    ++cnt;
                }
            }
        }
        
        int t = 0;
        while(!q.empty()){
            int sz = q.size();
            ++t;
            while(sz--){
                pair<int, int> cur = q.front();
                q.pop();
                for(int i=0;i<4;++i){
                    pair<int, int> nxt = make_pair(cur.first + dir[i][0], cur.second + dir[i][1]);
                    if(nxt.first>-1&&nxt.first<grid.size() && nxt.second>-1&&nxt.second<grid[nxt.first].size()){
                        if(grid[nxt.first][nxt.second] == 1){
                            grid[nxt.first][nxt.second] = 2;
                            q.push(nxt);
                            --cnt;
                        }
                    }
                }
            }
        }
        
        return cnt == 0 ? max(0, t-1) : -1;
    }
};
```

## [995. Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/description/)

赛后，看了一下讨论区。发现直接模拟也可以过。。。
标准解法应该是 贪心+区间标记

```
110 / 110 test cases passed.
Status: Accepted
Runtime: 5144 ms
Memory Usage: 16.3 MB
```

```

class Solution {
public:
    int minKBitFlips(vector<int>& A, int K) {
        int ans = 0;
        
        int n = A.size() - K;
        
        for(int i=0;i<=n;++i){
            if(A[i] == 0){
                ++ans;
                for(int j = 0;j<K;++j) A[i+j] = 1 - A[i+j];
            }
        }
        
        for(int i = n; i<A.size(); ++i){
            if(A[i] == 0) return -1;
        }
        
        return ans;
    }
};

```

## [996. Number of Squareful Arrays](https://leetcode.com/problems/number-of-squareful-arrays/description/)

题意：给定一个数组，求其中平方排列的个数，平方排列的要求是：数组的相邻元素之和是个平方数。

这里，我一开始是 直接枚举了排列情况，然后再遍历判断是否满足平方条件，超时了。因为排列的时间复杂度是阶乘级别，直接枚举排列有很多情况是不必要的。

所以，我们从平方角度出发来构造排列。

1. 先根据能否组成平方数来判断是否可以是相邻关系
2. 开始构造，枚举起点，注意排列去重

```
72 / 72 test cases passed.
Status: Accepted
Runtime: 1508 ms
Memory Usage: 189.3 MB
```

```
class Solution {
public:
    map<int,int> m;
    set<int> s;
    int n, ans;
    void dfs(int c, int cur){
        if(c == n){
            ++ans;
            return ;
        }
        
        for(auto it = m.begin(); it != m.end(); ++it){
            if(it->second == 0) continue;
            
            if(c == 0 || s.find(it->first + cur) != s.end()){
                --m[it->first];
                dfs(c+1, it->first);
                ++m[it->first];
            }
        }
    }
    
    int numSquarefulPerms(vector<int>& A) {
        ans = 0;
        
        n = A.size();
        for(int i=0;i*i<=1e9;++i){
            s.insert(i*i);
        }
        
        m.clear();
        for(int num : A){
            m[num]++;
        }
        
        dfs(0,0);
        
        return ans;
    }
};

```