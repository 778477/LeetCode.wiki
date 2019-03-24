|Rank|Score|Finish Time|Q1(4)|Q2(4)|Q3(5)|Q4(5)|
|:-:|:-|:-|:-|:-|:-|:-|
|1137/4456|9|1:19:29|1:12:56||1:19:29


因为这次比赛开始时间是9:30AM，所以我晚了尽一个小时。

不过排名居然比之前正常比赛还稍微高了一些，可能大家都还以为是10:30AM开赛吧：）



## [1020. Partition Array Into Three Parts With Equal Sum](https://leetcode.com/contest/weekly-contest-129/problems/partition-array-into-three-parts-with-equal-sum/)

直接暴力枚举i，j即可。时间复杂度是 A.size()

```
53 / 53 test cases passed.
Status: Accepted
Runtime: 84 ms
Memory Usage: 12.6 MB
```

```
class Solution {
public:
    bool canThreePartsEqualSum(vector<int>& A) {
        int sum = accumulate(A.begin(), A.end(), 0);
        if(sum % 3 != 0) return false;
        
        
        int a = 0;
        for(auto i=0;i<A.size();i++){
            a += A[i];
            if(a == sum / 3){
                int b = 0;
                for(auto j=i+1;j<A.size(); ++j){
                    b += A[j];
                    if(b == a && j+1 < A.size()) return true;
                }
            }
        }
        
        return false;
    }
};
```

## [1021. Best Sightseeing Pair](https://leetcode.com/contest/weekly-contest-129/problems/best-sightseeing-pair/)
看来是个动态规划，实际上贪心即可，维护一个数对于j来价值最大。  

`dp[i] = max(dp[i-1], A[i] + i); -1<i<j`

```
52 / 52 test cases passed.
Status: Accepted
Runtime: 68 ms
Memory Usage: 13 MB
```

```
class Solution {
public:
    int maxScoreSightseeingPair(vector<int>& A) {
        int ans = A[0] + A[1] - 1;
        int tmp = max(A[0], A[1] + 1);
        for(int i=2;i<A.size();i++){
            ans = max(ans, A[i] + tmp - i);
            tmp = max(tmp, A[i]+i);
        }
        return ans;
    }
};
```


## [1023. Binary String With Substrings Representing 1 To N](https://leetcode.com/problems/binary-string-with-substrings-representing-1-to-n/)

注意到， N的 binary string已经包含N/2,N/4...这个性质的时候。我们的复杂度又 10^9 变成了 5*10^8 只需要枚举 N/2个数即可。

```
23 / 23 test cases passed.
Status: Accepted
Runtime: 4 ms
Memory Usage: 8.7 MB
```

```
class Solution {
public:
    string itos(int n){
        string buf;
        
        while(n){
            buf += to_string(n%2);
            n>>=1;
        }
        reverse(buf.begin(), buf.end());
        return buf;
    }
    bool queryString(string S, int N) {
        int n = N/2;
        for(int i = N; i>n; --i){
            string str = itos(i);
            if(S.find(str) == string::npos) return false;
        }
        return true;
    }
};
```

