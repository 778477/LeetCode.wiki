
|Rank|Score|Finish Time|Q1(3)|Q2(4)|Q3(6)|Q4(6)|
|:--|:--|:--|:--|:--|:--|:--|
|611/4091|13|0:48:06|0:34:30|0:27:22|0:48:06|-|

又是第4题做不出来的一天,前三题发挥中规中矩。没有错误提交，但交题还是太慢了。

 [Q1. Last Stone Weight](https://github.com/778477/LeetCode/wiki/_new#1046-last-stone-weight)
 
 [Q2. Remove All Adjacent Duplicates In String](https://github.com/778477/LeetCode/wiki/_new#1047-remove-all-adjacent-duplicates-in-string)
 
 [Q3. Longest String Chain](https://github.com/778477/LeetCode/wiki/_new#1048-longest-string-chain)

 [Q4. 1049. Last Stone Weight II](https://leetcode.com/contest/weekly-contest-137/problems/last-stone-weight-ii/)

---

## [1046. Last Stone Weight](https://leetcode.com/contest/weekly-contest-137/problems/last-stone-weight/)

使用`priority_queue`处理即可。每次`pop`出当前堆中的最大值和第二最大值，进行处理

```
70 / 70 test cases passed.
Status: Accepted
Runtime: 0 ms
Memory Usage: 8.4 MB
```

```C++
class Solution {
public:
    int lastStoneWeight(vector<int>& stones) {
        int ans = 0;
        
        priority_queue<int> q;
        
        for(auto i : stones) q.push(i);
        
        
        while(q.size() > 1){
            int a = q.top();
            q.pop();
            int b = q.top();
            q.pop();
            
            if(a != b){
                q.push(a - b);
            }
        }
        
        return q.size() == 0 ? 0 : q.top();
    }
};
```


## [1047. Remove All Adjacent Duplicates In String](https://leetcode.com/contest/weekly-contest-137/problems/remove-all-adjacent-duplicates-in-string/)

这里我按照题意模拟，代码写的较为繁琐。

思路是使用`j = i+1`，进行遍历是否存在和当前字符`str[i]`相同的字符元素。注意相同的字符个数一定是要为偶数才能完全消除，若为奇数只能消除`n-1`个，最后需要剩一个字符。也就是说它的消除不会影响前一个字符。

```
98 / 98 test cases passed.
Status: Accepted
Runtime: 40 ms
Memory Usage: 15.3 MB
```

```C++
class Solution {
public:
    string removeDuplicates(string S) {
        string ans = S;
        
        while(1){
            bool flag = false;
            string next = "";
            for(int i=0;i<ans.length();++i){
                int j;
                for(j = i+1;j<ans.length(); ++j){
                    if(ans[j] != ans[i]) break;
                }
                
                if((j - i)%2 == 1){
                    next += string(1, ans[i]);
                } else {
                    flag = true;
                }
                
                i = j - 1;
            }
            
            ans = next;
            if(!flag) break;
        }
        
        return ans;
    }
};
```

## [1048. Longest String Chain](https://leetcode.com/contest/weekly-contest-137/problems/longest-string-chain/)

这里，我和大家做法不同的是：我并没有针对`string.length`做排序预处理逻辑。应该根据题意`length = n`依赖`length = n-1`。且数据规模为`1 <= words[i].length <= 16`。 所以，我遍历`words`针对长度做了分组。

则最后的答案为记录`dp[n][i]`出现过的最大值。
`dp[n][i] = max(dp[n][i], dp[n-1][j]), 0 <= i <= count(length==n), 0 <= j <= count(length == n-1)`


```
71 / 71 test cases passed.
Status: Accepted
Runtime: 200 ms
Memory Usage: 153 MB
```

```C++
class Solution {
public:
    bool isPredecessor(const string& a,const string& b){
        vector<int> aa(26, 0);
        vector<int> bb(26, 0);
        for(int i=0;i<a.length();++i) aa[a[i] - 'a']++;
        for(int i=0;i<b.length();++i) bb[b[i] - 'a']++;
        
        int diff = 0;
        
        for(int i=0;i<26;++i) diff += abs(aa[i] - bb[i]);
        
        return diff == 1;
    } 
    int longestStrChain(vector<string>& words) {
        vector<vector<string>> lenW(17,vector<string>(0));
        vector<vector<int>> dp(17,vector<int>(0));
        
        for(string w : words){
            lenW[w.length()].push_back(w);
            dp[w.length()].push_back(1);
        }
        
        int ans = 1;
        for(int i = 2; i<17;++i){
            for(int j = 0; j<lenW[i].size(); ++j){
                for(int k = 0; k<lenW[i-1].size(); ++k){
                    if(isPredecessor(lenW[i][j], lenW[i-1][k])){
                        dp[i][j] = max(dp[i][j], dp[i-1][k] + 1);
                        ans = max(dp[i][j], ans);
                    }
                }
            }
        }
        
        
        return ans;
    }
};
```


## [1049. Last Stone Weight II](https://leetcode.com/contest/weekly-contest-137/problems/last-stone-weight-ii/)