
|Rank|Score|Finish Time|Q1(4)|Q2(6)|Q3(6)|Q4(8)
|:--|:--|:--|:--|:--|:--|:--|
|1155 / 4765| 14 | 0:56:38 | - | 0:27:13 | - | 0:56:38


周六晚上睡的比较晚，看了一下`codeforces`的`div2`比赛。感觉俄罗斯的比赛不适合上班族打，有些是在工作日的凌晨开始。打完比赛，第二天的状态就挂了。

这次比赛，整体难度比上周要难一些。看分值就知道了。 卡题比较厉害，第一题`easy`我卡了半天。思路也偏了。成绩不理想，切题手速还是不行。

## [1025. Divisor Game](https://leetcode.com/problems/divisor-game/description/)

直接暴力枚举，需要额外内存做记忆化搜索。不然会超时，因为搜索的冗余状态比较多

```
40 / 40 test cases passed.
Status: Accepted
Runtime: 4 ms
Memory Usage: 8.3 MB
```

```
class Solution {
public:
    vector<int> vis;
    bool dfs(int N){
        if(vis[N] != -1) return vis[N];
        
        for(int i=1;i<N;i++){
            if(N % i == 0 && !dfs(N - i)) return vis[N] = true;
        }
        
        return vis[N] = false;
    }
    
    bool divisorGame(int N) {
        vis = vector<int>(1005, -1);
        return dfs(N);
    }
};
```

这题的最简单答案是判断`N`是否为偶数，若`N`为偶数。则Alice先手必输。`Alice`和`Bob`每轮取值策略是都取`x=1`


## [1026. Maximum Difference Between Node and Ancestor](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/description/)

水题，遍历的时额外维护两个变量`pmax`和`pmin`表示最小父节点值和最大父节点即可。

```
27 / 27 test cases passed.
Status: Accepted
Runtime: 8 ms
Memory Usage: 12.6 MB
```


```
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode(int x) : val(x), left(NULL), right(NULL) {}
 * };
 */
class Solution {
public:
    void dfs(TreeNode* node, int pmax, int pmin, int& ans){
        if(!node) return ;
        ans = max(ans, max(abs(pmax - node->val), abs(pmin - node->val)));
        
        int nmax = max(pmax, node->val);
        int nmin = min(pmin, node->val);
        
        dfs(node->left, nmax, nmin, ans);
        dfs(node->right, nmax, nmin, ans);
        
    }
    int maxAncestorDiff(TreeNode* root) {
        int ans = 0;
        if(!root) return ans;
        
        
        dfs(root->left, root->val, root->val, ans);
        dfs(root->right, root->val, root->val, ans);
        return ans;
    }
};
```

## [1027. Longest Arithmetic Sequence](https://leetcode.com/problems/longest-arithmetic-sequence/description/)

简单暴力模拟，水过了。时间复杂度不太理想 是N^3。评测机跑了`2576 ms`，居然也没判超时。

思路是，直接枚举等差数列的前两项， `A[i]`和`A[j]`。 这样等差数列的`d = A[j] - A[j]`。之后查看剩余的元素是否存在`A[k] = A[j] + d`。统计个数即可。

```
35 / 35 test cases passed.
Status: Accepted
Runtime: 2576 ms
Memory Usage: 8.5 MB
```

```
class Solution {
public:
    int longestArithSeqLength(vector<int>& A) {
        int ans = 0;
        
        for(int i=0;i<A.size(); i++){
            for(int j=i+1;j<A.size(); j++){
                int s = A[j] - A[i];
                int len = 2;
                int next = A[j];
                for(int k =j+1; k<A.size(); k++){
                    if(A[k] - next == s){
                        ++len;
                        next = A[k];
                    }
                }
                ans = max(ans, len);
            }
        }
        
        return ans;
    }
};
```

## [1028. Recover a Tree From Preorder Traversal](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/description/)

虽然是`hand`，但实际上并不难。
直接模拟，递归生成树即可。

```
104 / 104 test cases passed.
Status: Accepted
Runtime: 44 ms
Memory Usage: 31.1 MB
```

```
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode(int x) : val(x), left(NULL), right(NULL) {}
 * };
 */
class Solution {
public:
    string findSubstr(string s, int star, int deep){
        int bufCnt = 0;
        int idx = -1;
        int len = 0;
        for(int i = star; i<s.length(); i++){
            if(s[i] == '-'){
                bufCnt ++;
            } else {
                if(bufCnt == deep){
                    if(idx != -1){
                        len -= deep;
                        break;
                    }
                    
                    idx = i;
                }
                bufCnt = 0;
            }
            
            if(idx != -1) ++len;
        }
        
        return idx == -1 ? "" : s.substr(idx, len);
    }
    TreeNode *createTree(string s, int deep){
        if(s.empty()) return NULL;
        int val = 0;
        int i = 0;
        while(i < s.length() && s[i]>='0' && s[i]<='9'){
            val = val * 10 + (s[i] - '0');
            ++i;
        }
        TreeNode *p = new TreeNode(val);
        string leftSubstr = findSubstr(s, i, deep+1);
        string rightSubstr = "";
        if(i + leftSubstr.length() + 2*(deep+1) < s.length()){
            rightSubstr = s.substr(i + leftSubstr.length() + 2*(deep+1));
        }
        p->left = createTree( leftSubstr, deep+1);
        p->right = createTree( rightSubstr, deep+1);
        return p;
    }
    TreeNode* recoverFromPreorder(string S) {
        return createTree(S, 0);
    }
};
```