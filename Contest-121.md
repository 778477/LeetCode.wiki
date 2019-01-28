# Contest 121

这次比赛是懵的，在最后几分钟只提交了 984。后面三题，大致看了题意。期间还卡了一下优先队列的构造方法。。。

排名就不贴了，惨的一比。 下次如果要参加的话，得早起好好准备。

## [984. String Without AAA or BBB](https://leetcode.com/problems/string-without-aaa-or-bbb/description/)

给两个整数A和B，求构造一个字符串。 其中'a'出现次数为A，'b'出现次数为B。但不能出现连续三个相同字符。如'aaa'和'bbb'。

`It is guaranteed such an S exists for the given A and B` 题目保证给出的输入数据存在答案


基本构造策略：

若 A == B 则一一交叠出现即可 'abababa'

若 A > B 则优先使用 A字段两次

```C++
class Solution {
public:
    string strWithout3a3b(int A, int B) {
        int a,b;
        char aa,bb;
        if(A > B){
            a = A;
            b = B;
            aa = 'a';
            bb = 'b';
        } else {
            a = B;
            b = A;
            aa = 'b';
            bb = 'a';
        }
        
        string ans;
        int round = 1;
        while(a>0 || b>0){
            if(round % 2 == 1){
                if((a - b) >= 2){
                    ans.push_back(aa);
                    ans.push_back(aa);
                    a-=2;
                } else {
                    a -= 1;
                    ans.push_back(aa);
                }
            } else {
                if((b - a) >= 2){
                    ans.push_back(bb);
                    ans.push_back(bb);
                    b-=2;
                }else {
                    ans.push_back(bb);
                    b-=1;
                }
            }
            ++round;
        }
        return ans;
    }
};
```


## [983. Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/description/)

入门动态规划题。

状态转换 `dp[i] = min(dp[i-1] + costs[0], dp[j] + costs[1], dp[k] + costs[2])  {i-7<=j<=i-1, i-30<=k<=i-1}`



```Swift
class Solution {
    func mincostTickets(_ days: [Int], _ costs: [Int]) -> Int {
        var dp = [Int](repeatElement(0, count: days.count + 1))
        for i in 1...days.count{
            dp[i] = dp[i-1] + costs[0]
            for j in (0...i-1).reversed(){
                if days[i - 1] - days[j] < 7 {
                    dp[i] = min(dp[i], dp[j] + costs[1])
                }
                
                if days[i - 1] - days[j] < 30 {
                    dp[i] = min(dp[i], dp[j] + costs[2])
                }
            }
        }
        
        return dp[days.count]
    }
}
```

## [981. Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/description/)

hashmap + lower_bound 大体是map维护key-value， 然后按照timestamp 二分查找value


```C++

// testcase input io faster
static int x = [](){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);return 0;}();
class TimeMap {
public:
    
    /** Initialize your data structure here. */
    TimeMap() {
        
    }
    void set(string key, string value, int timestamp) {
        if(mp.find(key) == mp.end()){
            vector<string> str;
            vector<int> time;
            mp[key] = make_pair(str, time);
        }
        mp[key].first.push_back(value);
        mp[key].second.push_back(timestamp);
    }
    
    string get(string key, int timestamp) {
        if(mp.find(key) != mp.end()){
            auto iter = lower_bound(mp[key].second.begin(), mp[key].second.end(), timestamp);
            if(iter == mp[key].second.end()){
                return mp[key].first.back();
            }
            
            if( *iter == timestamp ){
                auto idx = iter - mp[key].second.begin();
                return mp[key].first[idx];
            } else if(iter != mp[key].second.begin()){
                auto idx = prev(iter) - mp[key].second.begin();
                return mp[key].first[idx];
            }
            
        }
        return "";
    }
private:
    unordered_map<string, pair<vector<string>, vector<int>> > mp;
};

```


## [982. Triples with Bitwise AND Equal To Zero](https://leetcode.com/problems/triples-with-bitwise-and-equal-to-zero/description/)

因为是三元组，我们可以枚举2元，记录次数。最后再枚举一次和记录的值再做一次&运算 

最后吐糟一下，相同的算法实现， `swift`比`C++`慢20倍

```
Accepted	7920 ms	swift
Accepted	392 ms	cpp
```

可能是 Swift的 `Optional`特性导致的


```Swift
class Solution {
    func countTriplets(_ A: [Int]) -> Int {
        var count = [Int:Int]()
        
        for i in 0..<A.count{
            for j in 0..<A.count{
                let val = A[i]&A[j]
                count[val] = count[val] == nil ? 1 : count[val]! + 1
            }
        }
        var ans = 0
        
        for i in 0..<A.count{
            for (key, val) in count{
                if A[i]&key == 0 {
                    ans += val
                }
            }
        }
        
        return ans
    }
}
```
