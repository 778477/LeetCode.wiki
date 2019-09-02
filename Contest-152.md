

## Contest 152

|Rank|Score|Finish Time|Q1(3)|Q2(4)|Q3(5)|Q4(6)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|610 / 5333|12|1:18:55|0:23:53|0:35:53|1:08:55|


### [1175. Prime Arrangements](https://leetcode.com/contest/weekly-contest-152/problems/prime-arrangements/)

题目大意：
> 给定n个数，从1到n。求组合数，组合要求1到n的质数都需要在质数下标中。


解题思路：
现在统计出1-n有多少个质数，然后计算排列组合数即可。

```C++
class Solution {
public:
    bool isPrime(int n){
        for(int i = 2; i<=sqrt(n); i++){
            if(n % i == 0) return false;
        }
        return true;
    }
    int primeCount(int n){
        int cnt = 0;
        for(int i = 2;i<=n;i++){
            if(isPrime(i)) ++cnt;
        }
        return cnt;
    }
    int numPrimeArrangements(int n) {
        int cnt = primeCount(n);
        int other = n - cnt;
        long long tmp = 1;
        const int INF = 1000000007;
        for(int i = 1;i<=cnt;i++){
            tmp *= i;
            if(tmp > INF) tmp%=INF;
        }
        for(int i = 1; i<=other;i++){
            tmp *= i;
            if(tmp > INF) tmp%=INF;
        }
        return tmp;
    }
};
```

### [1176. Diet Plan Performance](https://leetcode.com/contest/weekly-contest-152/problems/diet-plan-performance/)




```C++
class Solution {
public:
    int dietPlanPerformance(vector<int>& c, int k, int lower, int upper) {
        int ans = 0;
        int buf = 0;
        for(int i = 0; i<k; i++) buf += c[i];
        if(buf < lower) ans -= 1;
        else if(buf > upper) ans += 1;
        
        
        for(int i = 1;i+k<=c.size(); i++){
            buf -= c[i-1];
            buf += c[i+k-1];
            if(buf < lower) ans -= 1;
            else if(buf > upper) ans += 1;
        }
        
        return ans;
    }
};
```


### [1177. Can Make Palindrome from Substring](https://leetcode.com/contest/weekly-contest-152/problems/can-make-palindrome-from-substring/)

题目大意：
> 给定一个字符串`s`,每次查询有3个参数`left`,`right`,`k`。我们可以重新排列子串s[left-right]，然后可以挑选任意字母进行k次替换。如果这次查询的子串进行操作可以成为回文串的话，我们记为这次查询结果为`true`。反之，我们记为`false`


解题思路：
注意，可以重新排列子串的话，只要保证子串中相同的字母个数尽量为偶数。多出的奇数情况，可以使用`k`变换操作来抹平即可。
还有关于时间复杂度的问题，`n`次查询每次都重新统计子串的字母情况的话。存在重复计算，可以预处理一遍字符串，每次查询由`right`减去`left`即可

```C++
class Solution {
public:
    bool canMake(vector<int> mark, int count){
        int odd = 0;
        for(int i = 0; i < 26; ++i){
            if(mark[i] % 2 == 1) ++odd;
        }

        if(odd % 2 == 1) --odd;
        if((odd)/2 > count) return false;
        return true;
    }
    vector<bool> canMakePaliQueries(string s, vector<vector<int>>& queries) {
        vector<bool> ans;
        vector<vector<int>> dp(s.length()+1, vector<int>(26, 0));
        
        for(int i = 0;i<s.length(); i++){
            dp[i+1] = dp[i];
            dp[i+1][s[i]-'a']++;
        }
        
        for(auto& q : queries){
            // string subStr = s.substr(q[0], q[1]-q[0]+1);
            vector<int> tmp(26, 0);
            for(int i = 0; i<26; i++){
                tmp[i] = dp[q[1]+1][i] - dp[q[0]][i];
                // cout<<tmp[i]<<",";
            }
            // cout<<endl;
            ans.push_back(canMake(tmp, q[2]));
        }
        
        return ans;
    }
};
```


### [1178. Number of Valid Words for Each Puzzle](https://leetcode.com/contest/weekly-contest-152/problems/number-of-valid-words-for-each-puzzle/)

题目大意:
> 一个谜面`Puzzle`，我们说一个合理的谜底`word`必现满足以下条件：
1. `word`谜底中得包含`Puzzle`的首字母
2. `work`谜底中出现的字母，都得在`Puzzle`上可以找到

给定一组谜面，再给出一组谜底。求各个谜面的谜底个数。

>1 <= words.length <= 10^5

>4 <= words[i].length <= 50

>1 <= puzzles.length <= 10^4

>puzzles[i].length == 7

>words[i][j], puzzles[i][j] are English lowercase letters.
Each puzzles[i] doesn't contain repeated characters.

解题思路：
每个谜底和谜面都只包含小写字母，针对字符串做哈希运算。每一个字母对应一位二进制，则使用一个int32位整形可以表示一个字符串中出现的所有字母。

判断谜面中的字母是不是包含了谜底的全部字母，我们只需要判断 谜面的哈希值和谜底的哈希值做与运算之后是否还和谜底哈希值相等。

```C++
class Solution {
public:
    int hashString(string str){
        int ret = 0;
        for(int i = 0; i < str.length(); i++){
            ret |= (1 << (str[i]-'a'));
        }
        return ret;
    }
    vector<int> findNumOfValidWords(vector<string>& words, vector<string>& puzzles) {
        vector<int> ans;
        
        unordered_map<int,int> mp;
        vector<int> hashP;
        for(auto& w : words){
            mp[hashString(w)]++;
        }
        
        for(auto& p : puzzles){
            int val = hashString(p);
            int cnt = 0;
            for(int i = val; i > 0 ; i = (i - 1)&val){
                if(i & (1<<p[0]-'a')){
                    cnt += mp[i];
                }
            }
            ans.push_back(cnt);
        }
        return ans;
    }
};
```