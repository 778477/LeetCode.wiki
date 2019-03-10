|Rank|Name|Score|FinishTime|Q1(4)|Q2(4)|Q3(6)|Q4(8)|
|:---:|---|:---:|---|---|---|---|---|
|176 / 4629|778477| 19 |0:40:41|0:10:25|0:40:41|0:20:41|0:28:08|

因为这次题目水，历史最佳。 


## [1005. Maximize Sum Of Array After K Negations](https://leetcode.com/contest/weekly-contest-127/problems/maximize-sum-of-array-after-k-negations/)
简单贪心，优先翻转负数让和最大，最后将剩余K集中在一个最小的非负数上翻转。

```
class Solution {
public:
    int largestSumAfterKNegations(vector<int>& A, int K) {

        sort(A.begin(), A.end());
        
        for(int i=0;i<A.size() && K != 0; ++i){
            if(A[i] <= 0){
                --K;
                A[i] = -A[i];
            } else {
                break;
            }
        }
        
        sort(A.begin(), A.end());
        
        int ans = accumulate(A.begin(), A.end(), 0);
        if(K > 0 && K%2 == 1){
            ans -= A[0]*2;
        }
        
        return ans;
    }
};
```


## [1006. Clumsy Factorial](https://leetcode.com/contest/weekly-contest-127/problems/clumsy-factorial/)
模拟题，模拟之

```
class Solution {
public:
    int clumsy(int N) {
        vector<int> nums;
        for(int i=0;i<N;++i) nums.push_back(N-i);
        vector<int> tmp;
        for(int i=0;i<N;){
            int t = nums[i];
            if(i+2 < N){
                t = (nums[i]*nums[i+1]) / nums[i+2];
            } else if(i+1 < N){
                t = nums[i]*nums[i+1];
            }
            tmp.push_back(t);
            if(i+3 < N){
                tmp.push_back(nums[i+3]);
            }
            i+=4;
        }
        int ans = tmp[0];
        for(int i=1;i<tmp.size();++i){
            if(i & 1) ans += tmp[i];
            else ans -= tmp[i];
        }
        return ans;
    }
};
```

## [1007. Minimum Domino Rotations For Equal Row](https://leetcode.com/contest/weekly-contest-127/problems/minimum-domino-rotations-for-equal-row/)

简单贪心，感觉可能也不算贪心。正常模拟就可以了
```
class Solution {
public:
    int minDominoRotations(vector<int>& A, vector<int>& B) {

        int n = A.size();
        vector<int> p(10, 0);
        vector<int> a(10, 0);
        vector<int> b(10, 0);
        for(int i=0;i<n; ++i){
            ++p[A[i]],++a[A[i]],++b[B[i]];
            if(A[i] == B[i]) continue;
            ++p[B[i]];
        }
        
        int val = -1;
        int cnt = n;
        
        for(int i=1;i<7;++i){
            if(p[i] == A.size()){
                val = p[i];
                cnt = min(cnt, min(n - a[i], n - b[i]));
            }
        }
        
        return val == -1 ? -1 : cnt;
    }
};
```

## [1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/contest/weekly-contest-127/problems/construct-binary-search-tree-from-preorder-traversal/)

模拟题，应该题目定义的搜索二叉树子节点val没有相等于父节点的情况。所以还是比较方便遍历得出左子树和右子树。迭代创建即可

```
class Solution {
public:
    vector<int> left(vector<int> nums, const int num){
        vector<int> ans;
        
        for(int i=1;i<nums.size();++i){
            if(nums[i] < num) ans.push_back(nums[i]);
            else break;
        }
        return ans;
    }
    
    vector<int> right(vector<int> nums, const int num){
        vector<int> ans;
        for(int n : nums){
            if(n > num) ans.push_back(n);
        }
        return ans;
    }
    
    
    TreeNode* bstFromPreorder(vector<int>& p) {
        if(p.empty()) return NULL;
        
        TreeNode *root = new TreeNode(p[0]);
        vector<int> l = left(p, p[0]);
        vector<int> r = right(p, p[0]);
        root->left = bstFromPreorder(l);
        root->right = bstFromPreorder(r);
        return root;
    }
};
```
