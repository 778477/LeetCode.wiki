
|Rank|Name|Score|Finish|Time|Q1(4)|Q2(4)|Q3(6)|Q4(8)|
|---|---|---|---|---|---|---|---|---|
|1912 / 4288|778477|8|0:30:30|0:07:28|0:30:30||||

比赛总结：
Q1和Q2比较简单， 前半小时1A通过。节奏还可以。
到了后面又进入懵逼状态了， Q3题意没懂，没有理解插入规则感觉随意插入二叉树会退化成链表。赛后看别人的提交 只考虑右子树插入的情况。。。
Q4 到了11点半左右，才有的思路。针对`lamp`位置做哈希，方便查询的时候快速访问。 题意中的`we turn off any lamps that are at cell (x, y) or are adjacent 8-directionally (ie., share a corner or edge with cell (x, y).)` 错误解读成了只移除一盏灯。 比赛的时候，我只对(x,y)做哈希，查询还需要遍历一次。其实可以极致一点，针对任意位置的`lamp` 做x轴，y轴，对角线(x-y)和(x+y)哈希。然后在查询之后维护移除逻辑即可。

## [997. Find the Town Judge](https://leetcode.com/contest/weekly-contest-125/problems/find-the-town-judge/)
按照题意，维护信任个数即可，最后统计一下i是否满足被N-1人信任和信任0人条件

```
88 / 88 test cases passed.
Status: Accepted
Runtime: 200 ms
Memory Usage: 51.2 MB
```

```C++
class Solution {
public:
    int findJudge(int N, vector<vector<int>>& trust) {
        vector<int> in(N+5, 0);
        vector<int> out(N+5, 0);
        
        for(vector<int> tt : trust){
            ++in[tt[1]];
            ++out[tt[0]];
        }
        
        for(int i = 1; i<=N; ++i){
            if(in[i] == N-1 && out[i] == 0){
                return i;
            }
        }
        
        return -1;
    }
};
```
## [999. Available Captures for Rook](https://leetcode.com/contest/weekly-contest-125/problems/available-captures-for-rook/)
按照题意，枚举四个方向遍历即可

```
22 / 22 test cases passed.
Status: Accepted
Runtime: 4 ms
Memory Usage: 8.8 MB
```

```C++
class Solution {
public:
    const int dir[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
    int numRookCaptures(vector<vector<char>>& board) {
        int ans = 0;
        for(int i=0;i<8;i++){
            for(int j=0;j<8;j++){
                if(board[i][j] == 'R'){
                    for(int k = 0; k < 4; ++k){
                        int r = 0;
                        while(1){
                            int xx = i + dir[k][0]*r;
                            int yy = j + dir[k][1]*r;
                            if(xx<0||xx>7||yy<0||yy>7) break;
                            if(board[xx][yy] == 'B') break;
                            if(board[xx][yy] == 'p'){
                                ++ans;
                                break;
                            }
                            ++r;
                        }
                    }
                }
            }
        }
        return ans;
    }
};
```

## [998. Maximum Binary Tree II](https://leetcode.com/contest/weekly-contest-125/problems/maximum-binary-tree-ii/)

若大于当前节点，则当前节点为插入节点的左节点。反之将插入节点插入当前节点的右子树中

```
75 / 75 test cases passed.
Status: Accepted
Runtime: 8 ms
Memory Usage: 11.8 MB
```

```
class Solution {
public:
    TreeNode *dfs(TreeNode *root, int val){
        if(!root) return new TreeNode(val);
        
        if(val > root->val){
            TreeNode *node = new TreeNode(val);
            node->left = root;
            return node;
        }
        
        root->right = dfs(root->right, val);
        return root;
        
    }
    TreeNode* insertIntoMaxTree(TreeNode* root, int val) {
        return dfs(root, val);
    }
};
```

## [1001. Grid Illumination](https://leetcode.com/contest/weekly-contest-125/problems/grid-illumination/)

```
按照比赛思路，只做pair<int,int> 加遍历的话，在数据规模`1000000000`下是会超时的。 时间复杂度大概是 querytime(20000) * lamps(20000) 
Last executed input: 1000000000
32 / 33 test cases passed.
Status: Time Limit Exceeded

哈希 x轴，y轴，对角线之后 时间复杂度就是 querytime(20000)
33 / 33 test cases passed.
Status: Accepted
Runtime: 792 ms
Memory Usage: 116.4 MB

```

```C++
class Solution {
public:
    const int dir[9][2] = {{-1,-1},{-1,0},{-1,1},{0,1},{0,0},{0,-1},{1,1},{1,0},{1,-1}};
    set<pair<int,int>> s;
    map<int,int> xx,yy,dx,dy;
    void cln(){
        s.clear();
        xx.clear();
        yy.clear();
        dx.clear();
        dy.clear();
    }
    void ins(int x,int y){
        s.insert(make_pair(x,y));
        xx[x]++;
        yy[y]++;
        dx[x-y]++;
        dy[y+x]++;
    }
    void del(int x,int y){
        s.erase(make_pair(x,y));
        xx[x]--;
        yy[y]--;
        dx[x-y]--;
        dy[y+x]--;
    }
    vector<int> gridIllumination(int N, vector<vector<int>>& lamps, vector<vector<int>>& queries) {
        
        cln();
        
        for(vector<int> l : lamps){
            ins(l[0],l[1]);
        }
        
        vector<int> ans;
        
        for(vector<int> q : queries){
            ans.push_back(xx[q[0]] || yy[q[1]] || dx[q[0] - q[1]] || dy[q[1] + q[0]]);
            for(int i=0;i<9;i++){
                if(s.find(make_pair(q[0] + dir[i][0], q[1]+dir[i][1])) != s.end()){
                    del(q[0] + dir[i][0], q[1]+dir[i][1]);
                }
            }
        }
        
        return ans;
    }
};
```