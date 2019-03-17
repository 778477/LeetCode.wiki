|Rank|Name|Score|FinishTime|Q1(4)|Q2(4)|Q3(6)|Q4(8)|
|:---:|---|:---:|---|---|---|---|---|
|1616 / 5164|778477| 6 |0:31:27|0:19:03(1)|0:26:27|

这次rank估计又得回落了，sad~

Contest能不能顺利做出 6分以上的题是关键，得加强这方面的练习。 

## [1012. Complement of Base 10 Integer](https://leetcode.com/contest/weekly-contest-128/problems/complement-of-base-10-integer/)

比赛的时候一直纠结bitset的用法，发现取反 最高位是符号位且value也不对。就放弃了STL，浪费了一些时间
```
128 / 128 test cases passed.
Status: Accepted
Runtime: 4 ms
Memory Usage: 8.2 MB
```
```
class Solution {
public:
    int bitwiseComplement(int N) {
        if(!N) return 1;
        
        int ans = 0;
        int t = 1;
        while(N){
            if((N&0x1) == 0){
                ans = ans + t;
            }
            t<<=1;
            N>>=1;
        }
        return ans;
    }
};
```


## [1013. Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/contest/weekly-contest-128/problems/pairs-of-songs-with-total-durations-divisible-by-60/)
哈希之前出现过的time，即可

```
34 / 34 test cases passed.
Status: Accepted
Runtime: 76 ms
Memory Usage: 12.3 MB
```

```
// 500*2 = 1000
// 60*200 = 1200
class Solution {
public:
    int numPairsDivisibleBy60(vector<int>& time) {
        unordered_map<int,int> m;
        int ans = 0;
         // 60000 * (500/60)
        for(auto t : time){
            
            int cur = 60;
            while(cur < t) cur += 60;
            
            while((cur - t) <= 500){
                ans += m[cur-t];
                cur+=60;
            }
            
            ++m[t];
        }
        
        
        return ans;
    }
};
```

## [1014. Capacity To Ship Packages Within D Days](https://leetcode.com/contest/weekly-contest-128/problems/capacity-to-ship-packages-within-d-days/)

```
35 / 82 test cases passed.
Status: Wrong Answer
Submitted: 9 hours, 58 minutes ago
Input:
[147,73,265,305,191,152,192,293,309,292,182,157,381,287,73,162,313,366,346,47]
10
Output:
720
Expected:
602
```

比赛的时候，我的思路一直往 平均数想了，认为答案应该是大于等于平均数的一个值(其实这里没错)。实现上一直取了第一个超过平均数的子数组之和(这里想错了)。 且顺着这种贪心思路想， 划分的数组个数很容易小于 D。(答案偏大)

**错误实现**
```
// [1,2,3,4,5,6,7,8,9,10] sum = 55 avg = 55 / 5 = 11
//               sum, D, avg, 
// 1,2,3,4,5  // 55,  5, 11 
// 6,7        // 40,  4, 10
// 8,9        // 27,  3, 9  
// 10         // 19,  2, 9

// [3,2,2,4,1,4] sum = 16 avg = 16/3 = 5.3  6

// [1,2,3,1,1] sum = 8 avg = 2  
class Solution {
public:
    int shipWithinDays(vector<int>& w, int D) {
        
        int sum = accumulate(w.begin(), w.end(), 0);
        int avg = sum/D;
        int ans = -1, cur = 0;
        
        for(int i = 0; i < w.size(); ++i){
            if(cur < avg){
                cur += w[i];
            } else {
                ans = max(ans, cur);
                avg = (sum - cur) / (D - 1);
                D-=1;
                sum -= cur;
                cur = w[i];
                if(D >= (w.size() - 1 - i)){
                    cur = *max_element(w.begin()+i, w.end());
                    break;
                }
            }
        }
        
        
        return max(ans,cur);
    }
};
```

**正确实现**
二分枚举 sum，使其划分数组个数为D，然后逼近最小值
```
82 / 82 test cases passed.
Status: Accepted
Runtime: 28 ms
Memory Usage: 12.1 MB
```
```
// testcase input io faster
static int x = [](){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);return 0;}();


class Solution {
public:
    int shipWithinDays(vector<int>& w, int D) {
        
        int low = *max_element(w.begin(), w.end());
        int hight = accumulate(w.begin(), w.end(), 0);
        
        if(D == 1) return hight;
        if(D == w.size()) return low;
        
        while(low < hight){
            int mid = low + ((hight - low)>>1);
            int p = 0;
            int buf = 0;
            for(int i=0;i<w.size(); i++){
                if(buf + w[i] > mid){
                    p += 1;
                    buf = w[i];
                } else{
                    buf += w[i];
                }
                if(p > D) break;
            }
            p += 1;
            
            if(p > D){
                low = mid + 1;
            } else {
                hight = mid;
            }
        }
        
        return hight;
    }
};

```
