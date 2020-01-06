
|Rank|Score|Finish Time|Q1|Q2|Q3|Q4|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|331 / 5186 （Virtual）|20|0:54:29|0:04:21|0:15:51|0:30:32|0:49:29(1)|

## [1309. Decrypt String from Alphabet to Integer Mapping](https://leetcode.com/contest/weekly-contest-170/problems/decrypt-string-from-alphabet-to-integer-mapping/)

> Given a string s formed by digits ('0' - '9') and '#' . We want to map s to English lowercase characters as follows:

> Characters ('a' to 'i') are represented by ('1' to '9') respectively.
> Characters ('j' to 'z') are represented by ('10#' to '26#') respectively. 
> Return the string formed after mapping.

> It's guaranteed that a unique mapping will always exist.

题目大意：
给定一个只包含数字0-9和#字符的字符串。我们有这样的映射关系：
字母a-i对应，1-9. 字母j-z对应10#-26#。
求给定字符串的对应数字串。题目确保有唯一一个答案存在

直接遍历即可
```C++
class Solution {
public:
    string freqAlphabets(string s) {
        string str = "";
        for(int i = 0; i<s.length(); i++){
            int val = 1;
            if(i + 2 < s.length() && s[i+2] == '#'){
                val = (s[i]-'0')*10 + (s[i+1]-'0');
                i+=2;
            } else {
                val = s[i] - '0';
            }
            str += string(1, 'a'+val-1);
        }
        return str;
    }
};
```

## [1310. XOR Queries of a Subarray](https://leetcode.com/contest/weekly-contest-170/problems/xor-queries-of-a-subarray/)

> Given the array arr of positive integers and the array queries where queries[i] = [Li, Ri], for each query i compute the XOR of elements from Li to Ri (that is, arr[Li] xor arr[Li+1] xor ... xor arr[Ri] ). Return an array containing the result for the given queries.
```
Constraints:
1 <= arr.length <= 3 * 10^4
1 <= arr[i] <= 10^9
1 <= queries.length <= 3 * 10^4
queries[i].length == 2
0 <= queries[i][0] <= queries[i][1] < arr.length
```

题目大意：
给定一个正整数数组和一些查询区间，求查询区间的异或结果值。

注意：位运算异或的性质：相同为0，不同为1.即任意值和0异或等于任意值本身，任意值和本身异或得0.
这里，我们按照运算性质，可以维护一个前缀数组`dp[i]`在表示区间`[0,i]`的异或结果。
则有任意区间异或值`dp[i,j] = dp[j] ^ dp[i] ^ arr[i]`


```C++
class Solution {
public:
    vector<int> xorQueries(vector<int>& arr, vector<vector<int>>& queries) {
        vector<int> dp(arr.size(), 1);
        dp[0] = arr[0];
        for(int i = 1; i<arr.size(); i++) dp[i] = dp[i-1]^arr[i];
        
        vector<int> ans;
        for(auto& q : queries){
            ans.push_back(dp[q[1]]^dp[q[0]]^arr[q[0]]);
        }
        return ans;
    }
};
```

## [1311. Get Watched Videos by Your Friends](https://leetcode.com/contest/weekly-contest-170/problems/get-watched-videos-by-your-friends/)

题目大意:

> There are n people, each person has a unique id between 0 and n-1. Given the arrays watchedVideos and friends, where watchedVideos[i] and friends[i] contain the list of watched videos and the list of friends respectively for the person with id = i.

> Level 1 of videos are all watched videos by your friends, level 2 of videos are all watched videos by the friends of your friends and so on. In general, the level k of videos are all watched videos by people with the shortest path equal to k with you. Given your id and the level of videos, return the list of videos ordered by their frequencies (increasing). For videos with the same frequency order them alphabetically from least to greatest. 

> Constraints:
```
n == watchedVideos.length == friends.length
2 <= n <= 100
1 <= watchedVideos[i].length <= 100
1 <= watchedVideos[i][j].length <= 8
0 <= friends[i].length < n
0 <= friends[i][j] < n
0 <= id < n
1 <= level < n
if friends[i] contains j, then friends[j] contains i
```

题目有点长，大概意思是：
你有一些好友关系数据和他们的观影记录。
出现的好友被分配0-n的唯一id。我们定义level = 1，是你的好友，level = 2是你好友的好友。以此类推。
给定你的id和level。求在对应level中的好友观影记录，结果按照影片的观看次数升序排序，如果观看次数相同，则按照影片字典序排序

好友关系是一张无向图结构，我们可以使用`bfs`来做图的遍历，得到对应level的好友列表。在使用`map`来维护更新对应的影片观看次数。最后按照题目要求排序，得到答案。

```C++
class Solution {
public:
    vector<string> watchedVideosByFriends(vector<vector<string>>& watchedVideos, vector<vector<int>>& friends, int id, int level) {
        vector<int> vis(101, false);
        vis[id] = true;
        queue<int> q;
        q.push(id);
        while(level--){
            int sz = q.size();
            while(sz--){
                int now = q.front();
                q.pop();
                for(int next : friends[now]){
                    if(!vis[next]){
                        vis[next] = true;
                        q.push(next);
                    }
                }
            }
        }
        unordered_map<string, int> mp;
        while(!q.empty()){
            int cur = q.front();
            q.pop();
            for(auto& video : watchedVideos[cur]) ++mp[video];
        }
        
        vector<pair<string, int>> ans;
        for(auto it = mp.begin(); it != mp.end(); ++it) ans.push_back({it->first, it->second});
        
        sort(ans.begin(), ans.end(), [](const auto& lhs, const auto& rhs){
            if(lhs.second == rhs.second) return lhs.first < rhs.first;
            return lhs.second < rhs.second;
        });
        vector<string> ret;
        for(auto& it : ans) ret.push_back(it.first);
        return ret;
    }
};
```

## [1312. Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/contest/weekly-contest-170/problems/minimum-insertion-steps-to-make-a-string-palindrome/)

题目大意：
> Given a string s. In one step you can insert any character at any index of the string.
Return the minimum number of steps to make s palindrome.
A Palindrome String is one that reads the same backward as well as forward.

给定一个字符串，每次你可以在任意位置插入一个字符。求最少次使这个字符串成为回文串。

回文串定义：翻转的字符串仍等于原串。比如"上海自来水来自海上"就是一个中文回文串的例子。

直接`dfs`暴力搜索之，得到`TLE`。加上内存缓存，就过了。`dfs`代码比较短，不解释了~

```C++
class Solution {
public:
    vector<vector<int>> m;
    int dfs(const string& s, int l, int r){
        if(l == r) return 0;
        if(l > r) return 0;
        if(s[l] == s[r]) return dfs(s, l+1, r-1);
        if(m[l][r] != -1) return m[l][r];
        
        return m[l][r] = min(dfs(s, l+1, r), dfs(s, l, r-1)) + 1;
    }
    int minInsertions(string s) {
        m = vector<vector<int>>(s.length(), vector<int>(s.length(), -1));
        return dfs(s, 0, s.length() - 1);
    }
};
```
