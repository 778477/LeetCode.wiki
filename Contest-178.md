
|Rank|Score|Finish Time|Q1(3)|Q2(3)|Q3(5)|Q4(7)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|670/9210|14|1:17:33|0:05:34|0:17:08|-|1:17:33|

## 1365. How Many Numbers Are Smaller Than the Current Number
略

## 1366. Rank Teams by Votes

按照题意，遍历收集team的各个`Votes`最好有26个不同名次。然后提供排序方式按照题意要求完成即可。

```C++
class Solution {
public:
    string rankTeams(vector<string>& votes) {
        vector<vector<int>> rank = vector<vector<int>>(26, vector<int>(26));
        for(auto i = 0; i<votes.size(); i++) {
            for(auto j = 0; j<votes[i].length(); j++) {
                rank[votes[i][j] - 'A'][j]++;
            }
        }
        
        string ans = votes.front();
        sort(ans.begin(), ans.end(), [&](const auto& lhs, const auto& rhs){
            for(int i = 0; i<26; i++) {
                if(rank[lhs - 'A'][i] != rank[rhs - 'A'][i]) 
                    return rank[lhs-'A'][i] > rank[rhs-'A'][i];
            }
            return lhs < rhs;
        });
        
        return ans;
    }
};
```

## 1367. Linked List in Binary Tree

遍历枚举当前树的节点是否是链表的头节点。如果是的话，就递归验证子树是否符合要求。

注意：下面这个case是不满足的：
listNode: [1,4,6]
TreeNode: [1,2,4,6]

```C++
class Solution {
public:
    bool check(ListNode* head, TreeNode* root) {
        if(!head) return true;
        if(!root) return false;
        
        if(head->val != root->val) return false;
        return check(head->next, root->left) or check(head->next, root->right);
    }
    
    bool isSubPath(ListNode* head, TreeNode* root) {
        if(not head) return true;
        if(not root) return false;
        return check(head, root) or isSubPath(head, root->left) or isSubPath(head, root->right);
    }
};
```

## 1368. Minimum Cost to Make at Least One Valid Path in a Grid

基本`BFS`想法，需要使用`priority_queue`来维护保证当前优先使用最小`cost`节点达到终点。

```C++
class Solution {
public:
    typedef struct State {
        int x,y,cost;
        State(int _x, int _y, int _cost):x(_x),y(_y),cost(_cost){}
    }State;
    const int dir[5][2] = {{0,0}, {0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    int minCost(vector<vector<int>>& grid) {
        int n = grid.size(), m = grid[0].size();
        int vis[n][m];
        memset(vis, -1, sizeof(vis));
        auto cmp = [](const State& lhs, const State& rhs){
            return lhs.cost > rhs.cost;
        };
        priority_queue<State, vector<State>, decltype(cmp)> q(cmp);
        q.push({0,0,0});
        vis[0][0] = 0;
        while(!q.empty()) {
            auto now = q.top();
            q.pop();
            if(now.x == n-1 && now.y == m-1) return now.cost;
            
            for(int i = 1; i<5; i++) {
                int xx = now.x + dir[i][0];
                int yy = now.y + dir[i][1];
                int cost = now.cost + 1;
                if(i == grid[now.x][now.y]) --cost;
                if(xx>-1&&xx<n&&yy>-1&&yy<m&&(vis[xx][yy]==-1||vis[xx][yy]>cost)) {
                    vis[xx][yy] = cost;
                    q.push({xx,yy,cost});
                }
            }
        }
        return -1;
    }
};
```