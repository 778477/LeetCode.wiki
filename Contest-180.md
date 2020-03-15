
|Rank|Score|Finish Time| Q1(3)|Q2(4)|Q3(4)|Q4(6)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|3698/10047|11|1:34:36|0:08:02:|0:19:48|1:29:46|-|


## [1381. Design a Stack With Increment Operation](https://leetcode.com/contest/weekly-contest-180/problems/design-a-stack-with-increment-operation/)

> Design a stack which supports the following operations.

> Implement the CustomStack class:

> CustomStack(int maxSize) Initializes the object with maxSize which is the maximum number of elements in the stack or do nothing if the stack reached the maxSize.
void push(int x) Adds x to the top of the stack if the stack hasn't reached the maxSize.
int pop() Pops and returns the top of stack or -1 if the stack is empty.
void inc(int k, int val) Increments the bottom k elements of the stack by val. If there are less than k elements in the stack, just increment all the elements in the stack.

设计一个自定义栈结构，支持以下操作：

`CustomStack(int maxSize)`初始化实例传入`maxSize`，限制容器的最大容量。如果超过容量则忽略push操作

1. `push(int x)` 如果当前容量未达到`maxSize`则添加x到容器中
2. `int pop()` 返回栈顶元素，如果栈为空则返回-1
3. `void inc(int k, int val)`将栈底[0, k]的元素都增加`val`。如果当前栈没有k个元素(小于k)则认为将全部元素增加`val`


核心思路是如何维护inc的关系，这里我们可以使用`unordered_map<int, int>`来标记`k index`。当`pop`操作到k时，我们将元素的原始值在加上val返回。并更新`k-1`向底部传递这个inc。

```C++
class CustomStack {
public:
    stack<int> st;
    unordered_map<int, int> map;
    int maxSize_;
    CustomStack(int maxSize) {
        maxSize_ = maxSize;
    }
    
    void push(int x) {
        if (st.size() < maxSize_) st.push(x);
    }
    
    int pop() {
        if (st.empty()) return -1;
        int val = st.top();
        int sz = st.size();
        st.pop();
        if(map.find(sz) != map.end()) {
            int incre = map[sz];
            val += incre;
            map[sz] = 0;
            map[sz-1] += incre;
            // cout<<sz<<","<<map[sz-1]<<endl;
        }
        
        return val;
    }
    
    void increment(int k, int val) {
        map[min(k, (int)st.size())] += val;
    }
};

```

## [1382. Balance a Binary Search Tree](https://leetcode.com/contest/weekly-contest-180/problems/balance-a-binary-search-tree/)

> Given a binary search tree, return a balanced binary search tree with the same node values.

> A binary search tree is balanced if and only if the depth of the two subtrees of every node never differ by more than 1.

> If there is more than one answer, return any of them.

给定一个二叉搜索树，返回一颗二叉平衡搜索树。

二叉平衡搜索树：对于任意节点，该节点的左右子树深度相差不超过1。

按照有序序列构建二叉平衡搜索树。

**比赛的时候，我没注意到这是一颗搜索树。我按照满二叉树的定义进行构建，是不对的。没有保持搜索树的特性：节点的左节点小于节点值，节点的右节点大于节点值**

```C++
class Solution {
public:
    TreeNode *sortedArrayToBST(vector<int> &num) {
        if(num.size() == 0) return NULL;

        if(num.size() == 1)
        {
            TreeNode *root = new TreeNode(num[0]);
            return root;
        }

        return array2BST(num,0,num.size()-1);
    }
    
    void dfs(TreeNode *root, vector<int>& nums) {
        if(!root) return ;
        nums.push_back(root->val);
        dfs(root->left, nums);
        dfs(root->right, nums);
    }
    TreeNode* balanceBST(TreeNode* root) {
        vector<int> nums;
        dfs(root, nums);
        sort(nums.begin(), nums.end());
        return sortedArrayToBST(nums);
    }

    TreeNode* array2BST(vector<int>& num,int i,int j)
    {
        if(i == j)
        {
            TreeNode* root = new TreeNode(num[i]);
            return root;
        }
        int mid = i+((j-i)>>1);
        TreeNode* root = new TreeNode(num[mid]);

        if(mid != i)
            root->left = array2BST(num,i,mid-1);

        root->right = array2BST(num,mid+1,j);
        return root;
    }
};

```

## [1383. Maximum Performance of a Team](https://leetcode.com/contest/weekly-contest-180/problems/maximum-performance-of-a-team/)

> There are n engineers numbered from 1 to n and two arrays: speed and efficiency, where speed[i] and efficiency[i] represent the speed and efficiency for the i-th engineer respectively. Return the maximum performance of a team composed of at most k engineers, since the answer can be a huge number, return this modulo 10^9 + 7.

> The performance of a team is the sum of their engineers' speeds multiplied by the minimum efficiency among their engineers. 

有n个工程师，分别有`speed`和`efficiency`来描述他们的工作速度和工作效率。我们需要雇佣k个工程师来使团队的工作产能最大。
我们规定产能由 (speed[k1] + speed[k2] + ... + speed[kk]) * min(eff[k1], eff[k2], ..., eff[kk]);

核心思路：我们先按照效率进行降序排序，保证效率单调递减。这样我们遍历的时候可以很方便的计算当前团队的总产能。

total = sumSpeed * eff[i]。因为eff是降序，所以 min(eff[0], eff[1], .. eff[i]) = eff[i]。

使用优先队列来维护当前团队的所有speed，所以队列元素数量超过K，我们优先去掉speed最小的元素。

Tips: 当使用针对`vector<pair<int, int>>`容器进行`sort`的时候，排序优先对比`first`，然后对比`second`

```C++
class Solution {
public:
    int maxPerformance(int n, vector<int>& speed, vector<int>& eff, int k) {
        vector<pair<int, int>> engs;
        for(int i = 0; i<n; i++) {
            engs.push_back({eff[i], speed[i]});
        }
        sort(engs.rbegin(), engs.rend());
        priority_queue<int, vector<int>, greater<int>> pq;
        long sum = 0, ans = 0;
        for(int i = 0; i<n; i++) {
            sum += engs[i].second;
            pq.push(engs[i].second);
            if(pq.size() > k) {
                sum -= pq.top();
                pq.pop();
            }
            ans = max(ans, sum * engs[i].first);
        }
        
        constexpr long MOD = 1e9+7;
        return ans % MOD;
    }
};
```

Follow Up:
和1383类似的题：
[857. Minimum Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/description/)

```C++
class Solution {
public:
    double mincostToHireWorkers(vector<int>& q, vector<int>& w, int K) {
        int n = q.size();
        vector<pair<double, int>> ss;
        for(int i = 0; i<n; i++) {
            ss.push_back({w[i]*1.0/q[i], i});
        }
        sort(ss.begin(), ss.end());
        priority_queue<int, vector<int>, less<int>> pq;
        double ans = 1e9;
        int sumQ = 0;
        for(int i = 0; i<n; i++) {
            sumQ += q[ss[i].second];
            pq.push(q[ss[i].second]);
            if(pq.size() > K) {
                sumQ -= pq.top();
                pq.pop();
            }
            if(pq.size() == K) {
                ans = min(ans, sumQ * ss[i].first);
            }
        }
        return ans;
    }
};
```