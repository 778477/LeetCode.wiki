`leetcode 全球赛区排名`

|Rank|Score|Finish Time|Q1(3)|Q2(4)|Q3(5)|Q4(6)|
|:-|:-|:-|:-|:-|:-|:-|
|641/6058|18|1:25:34|0:05:04|0:50:18(2)|0:28:22|1:15:34|

`leetcode-cn 中国赛区排名`

|Rank|Score|Finish Time|Q1(3)|Q2(4)|Q3(5)|Q4(6)|
|:-|:-|:-|:-|:-|:-|:-|
|122/1568|18|1:15:48|0:05:18|0:50:32|0:28:37|1:15:48|

同一个周赛，两个赛区是分别计算排名的。
我主要在美区(英文题面)提交，通过之后然后在中国赛区同步提交。所以在罚时上中国赛区的排名计算更加有优势。


## [1252. Cells with Odd Values in a Matrix](https://leetcode.com/contest/weekly-contest-162/problems/cells-with-odd-values-in-a-matrix/)

题目大意：

> 给定一个长为`n`,宽为`m`的二维数组，单元格初始化值均为0.再给定一组操作数(r, c)，操作数中的r表示下标为r的行单元格数值自增，操作数中的 c表示下标为c的列单元格数值自增。 求最后有多少个数值为奇数的单元格。

> Constraints:

> 1 <= n <= 50

> 1 <= m <= 50

> 1 <= indices.length <= 100

> 0 <= indices[i][0] < n

> 0 <= indices[i][1] < m

解题思路：
看了一下数据范围，直接模拟即可。

```C++
class Solution {
public:
    int oddCells(int n, int m, vector<vector<int>>& indices) {
        vector<vector<int>> mt(n, vector<int>(m, 0));
        for(int i = 0; i<indices.size(); i++){
            int x = indices[i][0];
            int y = indices[i][1];
            for(int j = 0; j<m; j++) ++mt[x][j];
            for(int j = 0; j<n; j++) ++mt[j][y];
        }
        int ans = 0;
        for(int i = 0; i<n; i++)
            for(int j = 0; j<m; j++)
                if(mt[i][j]&0x01) ++ans;
        
        return ans;
    }
};
```

也有更加优雅的算法，不需要模拟到具体的单元格数值。先统计行列的递增奇数次的情况，再减去行列重叠的单元格数。

```C++
class Solution {
public:
    int oddCells(int n, int m, vector<vector<int>>& indices) {
        vector<int> row(n, 0);
        vector<int> col(m, 0);
        for(auto& ind : indices){
            ++row[ind[0]];
            ++col[ind[1]];
        }
        int r = 0, c = 0;
        for(int i = 0; i<n; i++) if(row[i]&0x01) ++r;
        for(int i = 0; i<m; i++) if(col[i]&0x01) ++c;
        
        return r*m + c*n - 2*r*c;
    }
};
```


## [1253. Reconstruct a 2-Row Binary Matrix](https://leetcode.com/contest/weekly-contest-162/problems/reconstruct-a-2-row-binary-matrix/)

题目大意：
> 有一个2行n列的矩阵，满足以下性质：
> 1. 该矩阵的单元格数值为1或0
> 2. 第1行的单元格数值和为 `upper`
> 3. 第2行的单元格数值和为 `lower`
> 4. 每第i列的单元格数值和 为`colsum[i]`

> 给定`upper`，`lower`，`colsum`。请构造出一个符合性质的矩阵，若存在多个，返回其中任意一个即可。若不存在，返回一个空数组。

> Constraints:

> 1 <= colsum.length <= 10^5

> 0 <= upper, lower <= colsum.length

> 0 <= colsum[i] <= 2

解题思路：

由题意可得:
colsum[i]=2的时候，matrix[0][i] = 1, matrix[1][i] = 1。 
colsum[i]=0的时候，matrix[0][i] = 0, matrix[1][i] = 0
当colsum[i] = 1的时候，我们需要枚举matrix[0][i] = i 或者 matrix[1][i] = 1的情况。仔细想想发现，并没有条件限制我们先放第1行，或者先放第2行。也就所以说，我们可以任意选择放置。直到最后满足lower和upper均为0。

```C++
class Solution {
public:
    vector<vector<int>> reconstructMatrix(int upper, int lower, vector<int>& colsum) {
        vector<vector<int>> ans(2, vector<int>(colsum.size(), 0));
        int two = 0;
        for(int i = 0; i<colsum.size(); i++){
            if(colsum[i] == 2){
                two++;
                ans[0][i] = ans[1][i] = 1;
            } 
        }
        if(two > lower || two > upper) return {};
        lower -= two;
        upper -= two;
        
        for(int i = 0; i<colsum.size(); ++i){
            if(colsum[i] != 1){
                continue;
            }
            if(lower > 0){
                --lower;
                ans[1][i] = 1;
            } else if(upper > 0){
                --upper;
                ans[0][i] = 1;
            } else {
                return {};
            }
        }
        if(lower > 0 || upper > 0) return {};
        return ans;
    }
};
```

## [1254. Number of Closed Islands](https://leetcode.com/contest/weekly-contest-162/problems/number-of-closed-islands/)

题目大意：
> 给定一个2维数组，`0`表示陆地，`1`表示海洋。如果一块陆地四周都是海洋，我们称之为封闭的岛屿。求统计封闭的岛屿个数

解题思路：
经典的搜索题，直接`bfs`或者`dfs`都可以。

```C++
class Solution {
public:
    vector<vector<bool>> vis;
    int n,m;
    
    bool isEndge(int x, int y){
        return (x==0 || x == n-1 || y == 0 || y == m-1);
    }
    
    bool isClosedIsland(int x, int y, auto& grid){
        vis[x][y] = true;
        bool ret = true;
        queue<pair<int,int>> q;
        q.push({x,y});
        
        const int dir[4][2] = {{0,1}, {1,0}, {0,-1}, {-1,0}};
        
        while(!q.empty()){
            pair<int, int> now = q.front();
            q.pop();
            if(isEndge(now.first, now.second)) ret = false;
            
            for(int i = 0; i<4;i++){
            int xx = now.first  + dir[i][0];
            int yy = now.second + dir[i][1];
            if(xx>-1&&xx<n&&yy>-1&&yy<m&&!vis[xx][yy]&&grid[xx][yy]==0){
                vis[xx][yy] = true;
                q.push({xx,yy});
            }
        }
        }
        
        return ret;
    }
    
    int closedIsland(vector<vector<int>>& grid) {
        n = grid.size();
        m = grid[0].size();
        vis = vector<vector<bool>>(n, vector<bool>(m, false));
        
        int ans = 0;
        for(int i = 0; i<n; i++){
            for(int j = 0; j<m; j++){
                if(grid[i][j] == 0 && !vis[i][j] && isClosedIsland(i,j,grid)){
                    ++ans;
                }
            }
        }
        return ans;
    }
};
```

## [1255. Maximum Score Words Formed by Letters](https://leetcode.com/contest/weekly-contest-162/problems/maximum-score-words-formed-by-letters/)

题目大意：
> 给出一张词表`words`，一张字母表`letters`和一张得分表`score`。`score[0]、score[1]、score[2]...score[25]`中对应了字母`a、b、c...z`的字母分数。
> 求使用字母表中字母拼写出位于词表的单词，使得最后的得分最大。字母表中的字母不可重复使用。词表中的单词也只能被拼写一次。

> Constraints:

> 1 <= words.length <= 14
> 1 <= words[i].length <= 15
> 1 <= letters.length <= 100
> letters[i].length == 1
> score.length == 26
> 0 <= score[i] <= 10
> words[i], letters[i] contains only lower case English letters.

解题思路：
观察数据范围：`words.length <= 14`。即答案的组合数最多为2的14次方，这个复杂度可以使用暴力枚举。
剩下的逻辑，就是对我们枚举的各个组合进行`letters`的可行性验证即可。

这里，我直接枚举了 `1 到 (2<<words.size()) - 1`的组合情况，二进制中的01表示words[i]是否被取用。

```C++
class Solution {
public:
    int countVal(vector<int>& letters, string word, vector<int> score){
        int ret = 0;
        
        vector<int> mp = vector<int>(26, 0);
        for(auto& c : word) mp[c - 'a']++;
        
        for(int i = 0; i<26; i++) if(mp[i] > letters[i]) return 0;
        
        
        for(int i = 0; i<26; i++){
            ret = ret + score[i] * mp[i];
            letters[i] -= mp[i];
        }
        
        return ret;
    }
    
    int maxScoreWords(vector<string>& words, vector<char>& letters, vector<int>& score) {
        int ans = 0;
        
        vector<int> lvals = vector<int>(26, 0);
        for(char & c : letters) ++lvals[c - 'a'];
        
        
        int end = (2<<(words.size())) - 1;
        for(int i = 1; i<=end; i++){
            vector<int> tmp = lvals;
            int val = 0;
            for(int j = 0; j<words.size(); j++){
                if((i&(1<<j)) == 0) continue;
                val += countVal(tmp, words[j], score);
            }
            
            ans = max(ans, val);
        }
        
        return ans;
    }
};
```

