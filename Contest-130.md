|Rank|Score|Finish Time|Q1(4)|Q2(5)|Q3(5)|Q4(5)
|:--:|--|--|--|--|--|--|
|1253 / 5277|14|1:32:10|0:50:34(2)||1:22:10|0:24:05



## [1029. Binary Prefix Divisible By 5](https://leetcode.com/contest/weekly-contest-130/problems/binary-prefix-divisible-by-5/)

水题，第一次提交没有注意到`1 <= A.length <= 30000`，数据规模是2的30000次方，按照模拟思路来做爆int了。
第二次提交，没有注意`N_i`是以`N_i-1`作为高位。  这里使用取余的计算性质即可。时间复杂度是`A.length`

```C++
//24 / 24 test cases passed.
//Status: Accepted
//Runtime: 12 ms
//Memory Usage: 10.9 MB

class Solution {
public:
    vector<bool> prefixesDivBy5(vector<int>& A) {
        vector<bool> ans;
        int n = 0;
        int base = 1;
        for(auto i=0;i<A.size();++i){
            n <<= 1;
            n = n + A[i];
            n %= 5;
            
            if(n == 0){
                ans.push_back(true);
            } else {
                ans.push_back(false);
            }
        }
        
        
        return ans;
    }
};
```


## [1030. Next Greater Node In Linked List](https://leetcode.com/contest/weekly-contest-130/problems/next-greater-node-in-linked-list/)
看上去比较难，实际上也是一个水题。 维护一个后驱数组保存当前`val`的`next greater node`。
则取值策略上就对于当前`i`来说，如果`i+1`就是它的`next greater node`，那么直接保存。反之查看`i+1`的`next greater node`。直到没找到，记为`{0，-1}`表示`next greater node`不存在

```C++

//76 / 76 test cases passed.
//Status: Accepted
//Runtime: 216 ms
//Memory Usage: 29.4 MB

class Solution {
public:
    
    vector<int> nextLargerNodes(ListNode* head) {
        vector<int> nums;
        ListNode* tmp = head;
        while(tmp){
            nums.push_back(tmp->val);
            tmp = tmp->next;
        }
        int n = nums.size();
        vector<pair<int,int>> dp(nums.size(), {0,-1});
        dp[n-1] = {0,-1};
        
        for(int i = n-2; i>-1;--i){
            if(nums[i+1] > nums[i]){
                dp[i] = {nums[i+1], i+1};
            } else {
                int next = dp[i+1].second;
                while(next != -1){
                    if(nums[next] > nums[i]){
                        dp[i] = {nums[next], next};
                        break;
                    }
                    next = dp[next].second;
                }
            }
        }
        
        vector<int> ans;
        for(auto i=0;i<n;i++){
            ans.push_back(dp[i].first);
        }
        return ans;
    }
};
```

## [1031. Number of Enclaves](https://leetcode.com/contest/weekly-contest-130/problems/number-of-enclaves/)

典型的图遍历问题，可以用`bfs`，`dfs`或者并查集表示连通性，都可以做。 `one commit Accepted`是表示你已经熟练掌握这种算法的最好证明。

```C++

//56 / 56 test cases passed.
//Status: Accepted
//Runtime: 60 ms
//Memory Usage: 15.1 MB

class Solution {
public:
    const int dir[4][2] = {{0,1},{1,0},{-1,0},{0,-1}};
    int numEnclaves(vector<vector<int>>& A) {
        int ans = 0;
        
        int n = A.size();
        int m = A[0].size();
        queue<pair<int,int>> q;
        vector<vector<bool>> vis(n,vector<bool>(m,false));
        
        
        for(auto i=0;i<n;i++){
            for(auto j=0;j<m;j++){
                if(A[i][j] == 1){
                    ++ans;
                    if(i == 0 || j == 0 || i == n-1 || j == m-1 && !vis[i][j]){
                        vis[i][j] = true;
                        q.push({i,j});
                    }
                }
            }
        }
        
        ans -= q.size();
        
        while(!q.empty()){
            auto now = q.front();
            q.pop();
            for(int i=0;i<4;i++){
                int xx = now.first + dir[i][0];
                int yy = now.second + dir[i][1];
                if(xx>-1&&xx<n&&yy>-1&&yy<m && !vis[xx][yy] && A[xx][yy] == 1){
                    --ans;
                    vis[xx][yy] = true;
                    q.push({xx,yy});
                }
            }
        }
        
        
        return ans;
    }
};
```
