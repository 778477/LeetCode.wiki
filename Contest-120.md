Leetcode Contest 120 解题报告：

这次周赛的排名是 `654 / 3876`。 

## [977. Squares of a Sorted Array](https://leetcode.com/contest/weekly-contest-120/problems/squares-of-a-sorted-array/)

签到题，直接拍代码

```C++
class Solution {
public:
    vector<int> sortedSquares(vector<int>& A) {
        vector<int> ans;
        for(int a:A){
            ans.push_back(a*a);
        }
        sort(ans.begin(),ans.end());
        return ans;
    }
};
```

## [978. Longest Turbulent Subarray](https://leetcode.com/contest/weekly-contest-120/problems/longest-turbulent-subarray/)
注意`1 <= A.length <= 40000`， 数组至少有一个数，所以答案最小是1。 ans忘了初始化为1。错误提交了一次。


```C++
class Solution {
public:
    int maxTurbulenceSize(vector<int>& A) {
        vector<int> odd(A.size(), 1);
        vector<int> even(A.size(), 1);
        int ans = 1;
        
        for(int i=1;i<A.size();++i){
            if(A[i] > A[i-1]){
                odd[i] = even[i-1] + 1;
            } else if(A[i] < A[i-1]){
                even[i] = odd[i-1] + 1;
            }
            
            ans = max(ans, max(odd[i],even[i]));
        }
        
        return ans;
    }
};
```

## [979. Distribute Coins in Binary Tree](https://leetcode.com/contest/weekly-contest-120/problems/distribute-coins-in-binary-tree/)
比赛的时候没有思路，囧

赛后想了一下，可以从一颗只有三个节点(最小满二叉树)的情况分析。

情况1 ： coinCount == nodeCount  

情况2 ： coinCount > nodeCount

情况3 ： coinCount < nodeCount

这三种情况，都需要先内部分配，然后向父节点传递多余的coin。

```
class Solution {
public:
    int dfs(TreeNode *root, int &ans){
        if(!root) return 0;
        
        if(!root->left && !root->right){
            return root->val - 1; // n, 0, -n
        }
        
        int leftCoin = dfs(root->left, ans);
        int rightCoin = dfs(root->right, ans);
        ans = ans + abs(leftCoin);
        ans = ans + abs(rightCoin);
        return root->val - 1 + leftCoin + rightCoin; // subtree n,0,-n
    }
    int distributeCoins(TreeNode* root) {
        int ans = 0;
        dfs(root, ans);
        return ans;
    }
};

```

## [980. Unique Paths III](https://leetcode.com/contest/weekly-contest-120/problems/unique-paths-iii/)
`1 <= grid.length * grid[0].length <= 20`, 数据规模来看可以直接暴力遍历。这里我错误的以为给出的二维数组是 行数和列数是相同的，运行的答案一直是0。 卡了半天，最后在11：56的时候才发现。 一次提交就过了

```C++
typedef pair<int, int> P;
const int dir[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
struct status{
    P p;
    int step;
};

class Solution {
public:
    void dfs(vector<vector<int>> grid, vector<vector<bool>>& vis, P star, int step, int& ans, int cnt){

        if(grid[star.first][star.second] == 2){
            ans += (step == cnt);
            return ;
        }
        
        for(int i=0;i<4;++i){
            int xx = star.first + dir[i][0];
            int yy = star.second + dir[i][1];
            if(xx > -1 && xx < grid.size() && yy > -1 && yy < grid[xx].size() && grid[xx][yy] != -1 && !vis[xx][yy]){
                vis[xx][yy] = true;
                dfs(grid, vis, make_pair(xx, yy), grid[xx][yy] == 0 ? step + 1 : step, ans, cnt);
                vis[xx][yy] = false;
            }
        }
    }
    
    int uniquePathsIII(vector<vector<int>>& grid) {
        
        int cnt = 0;
        P star;
        for(int i = 0;i<grid.size();++i){
            for(int j=0;j<grid[i].size(); ++j){
                int a = grid[i][j];
                if(a == 0){
                    ++cnt;
                } else if(a == 1){
                    star = make_pair(i,j);
                }
            }
        }
        int ans = 0;
        int n = max(grid.size(), grid[0].size());
        vector<vector<bool>> vis(n, vector<bool>(n, false));
        vis[star.first][star.second] = true; 
        dfs(grid, vis, star, 0, ans, cnt);
        return ans;
    }
};
```