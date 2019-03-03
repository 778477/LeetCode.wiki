
|Rank|Name|Score|FinishTime|Q1(4)|Q2(4)|Q3(6)|Q4(8)|
|:---:|---|:---:|---|---|---|---|---|
|1586/4564|778477|8|0:32:10|0:14:42|0:27:10(1)

还算发挥正常。。前半小时完成2题。因为对C++的内存管理不太熟悉，导致Q2错误提交了一次。

Q3没有在比赛期间完成有点可惜。 

Q4看题意，应该也是DP。表示无能为力 🤷‍♀️

## [1002. Find Common Characters](https://leetcode.com/contest/weekly-contest-126/problems/find-common-characters/)

简单哈希
```
83 / 83 test cases passed.
Status: Accepted
Runtime: 16 ms
Memory Usage: 11.8 MB
```

```C++
class Solution {
public:
    vector<string> commonChars(vector<string>& A) {
        vector<vector<int>> d(100, vector<int>(26, 0));
        for(int i = 0;i<A.size();++i){
            for(int j = 0;j<A[i].length(); ++j){
                ++d[i][A[i][j] - 'a'];
            }
        }
        
        vector<string> ans;
        for(int i=0;i<26;++i){
            int tmp = d[0][i];
            for(int j = 0;j<A.size();++j){
                tmp = min(tmp, d[j][i]);
            }
            
            for(int j = 0; j<tmp; ++j){
                ans.push_back(string(1, 'a'+i));
            }
        }
        
        return ans;
        
    }
};
```

## [1003. Check If Word Is Valid After Substitutions](https://leetcode.com/contest/weekly-contest-126/problems/check-if-word-is-valid-after-substitutions/)

有点像之前那题`stamp`，直接贪心枚举是否成立即可。 这里我while迭代一开始返回一个string，提示爆内存了。修改为引用，无返回值。猜测可能是迭代调用`dd`函数产生的返回值没有及时释放。

```
74 / 74 test cases passed.
Status: Accepted
Runtime: 544 ms
Memory Usage: 716.5 MB
```

```C++
class Solution {
public:
    
    int bm(string S){
        int n = S.length() - 2;
        for(int i = 0;i<n;i++){
            if(S[i] == 'a' && S[i+1] == 'b' && S[i+2] == 'c'){
                return i;
            }
        }
        return -1;
    }
    void dd(int cur, string& t){
        t =  t.substr(0, cur) + t.substr(cur+3, t.length() - cur - 2);
    }
    
    bool isValid(string S) {
        string tmp = S;
        int cur = bm(tmp);
        while(cur != -1){
            dd(cur, tmp);
            cur = bm(tmp);
        }
        
        return tmp.length() == 0;
    }
};
```

## [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/description/)

在比赛的时候没有做出来，有点可惜。还是自身问题，分析的时候偏向于思考建立二维的动态规划的，结果一直卡在20000的数据规模，建立二维dp如何不爆内存的问题上。。最后比赛结束洗脸的时候才发现根本不需要二维。直接枚举0的位置就可以，加上一些预处理

```
ans = dp[i-1] + index(i+k) - index(i), dp[i-1]表示i位置的前连续1个数， i...i+k 表示连续填充k个0之后的全1区间。 区间长度就是i位置的后联系1个数。 注意边界处理，有一个剪枝就是如果i+k已经超过A.size()了，说明不需要再枚举后面k个位置了。答案已经确定了
```

```
46 / 46 test cases passed.
Status: Accepted
Runtime: 80 ms
Memory Usage: 19.5 MB
```

```C++

class Solution {
public:
    int longestOnes(vector<int>& A, int K) {
        vector<int> dp(A.size(), 0);
        vector<int> z;
        dp[0] = A[0];
        int ans = dp[0];
        
        if(A[0] == 0) z.push_back(0);
        
        for(int i=1;i<A.size();++i){
            dp[i] = A[i] == 0 ? 0 : dp[i-1] + 1;
            if(A[i] == 0) z.push_back(i);
            ans = max(ans, dp[i]);
            
        }
        
        if(K == 0) return ans;
        if(K >= z.size()) return A.size();
        
        
        for(int i=0;i<z.size();i++){
            ans = max(ans, (z[i]>0?dp[z[i]-1]:0) + (i+K>=z.size() ? (int)A.size() - z[i] : z[i+K] - z[i]));
            if(i+K >= z.size()) break;
        }
        return ans;
    }
};
```