
## [5087. Letter Tile Possibilities](https://leetcode.com/problems/letter-tile-possibilities/description/)

### 题目翻译：
> You have a set of tiles, where each tile has one letter tiles[i] printed on it.  Return the number of possible non-empty sequences of letters you can make.

你有n块瓷砖，求有多少个排列组合方式。

### 解题思路：

得益于`C++ STL`中的`next_permutation`，我们可以轻易的得到下一个排列串。其中排列串的子串都是答案集合的子集。我们直接去重即可

### 代码实现

使用`next_permutation` 标准模板库 
```C++
class Solution {
public:
    int numTilePossibilities(string tiles) {
        set<string> dup;
        sort(tiles.begin(), tiles.end());
        do {
            for(int i=0;i<tiles.length();i++){
                dup.insert(tiles.substr(0,i+1));
            }
        } while (next_permutation(tiles.begin(), tiles.end()));
        
        return dup.size();
    }
};
```

递归回溯，自己构造排列组合情况

```C++

class Solution {
public:
    vector<bool> vis;
    void dfs(string cur, set<string>& dup, const string& tiles){
        if(cur.length() >= 1){
            dup.insert(cur);
        }
        
        for(int i=0; i<tiles.length(); i++){
            if(!vis[i]){
                vis[i] = true;
                dfs(cur + string(1, tiles[i]), dup,tiles);
                vis[i] = false;
            }
        }
    }
    int numTilePossibilities(string tiles) {
        set<string> dup;
        sort(tiles.begin(), tiles.end());
        vis = vector<bool>(tiles.length(), false);
        
        dfs("", dup, tiles);
        
        return (int)dup.size();
    }
};

```

## [5086. Smallest Subsequence of Distinct Characters](https://leetcode.com/problems/smallest-subsequence-of-distinct-characters/description/)

看评论区得知是 [316. Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/description/)原题，两题的`solution`可以相互提交并通过~

可惜比赛的时候，我居然忘记了`316`的解题思路。

### 题目翻译
> Return the lexicographically smallest subsequence of text that contains all the distinct characters of text exactly once.

给定一段文本，请返回字典序最小的子序列。子序列包含了文本所有出现过的字符且不能有重复的字符存在。

### 解题思路
首先，我们想一下 答案是一定存在的。
我们按照贪心思想来构建答案， 优先选择最小的字符来保证构建出来的解是字典序最小。最小字符选择需要满足以下条件再能继续构造：
我们假设text串长度为n，共有m个不同字符。

1. 当前串最小字符为 x，i为x字符最早出现的index。则有text[i...n]仍存在m-1个除x之外的不同字符个数。

反之，如果最小字符x不存在这样的条件。我们就枚举第二小字符。。

### 实现代码

```C++

class Solution {
public:
    string smallestSubsequence(string text) {
        if(text.length() < 1) return "";
        
        
        unordered_map<char, int> last;
        unordered_map<char, int> first;
        vector<char> cs;
        for(auto i = 0; i<text.length(); ++i){
            last[text[i]] = i;
            if(first.find(text[i]) == first.end()){
                first[text[i]] = i;
                cs.push_back(text[i]);
            }
        }
        sort(cs.begin(), cs.end());
        
        int idx = 0;
        char target = '?';
        
        for(int i = 0; i<cs.size(); i++){
            int cnt = 0;
            idx = first[cs[i]];
            for(int j = 0; j<cs.size(); j++){
                if(i == j) continue;
                
                if(idx < last[cs[j]]){
                    cnt++;
                }
            }
            
            if(cnt == cs.size() - 1){
                target = cs[i];
                break;
            }
        }
        
        
        string nextText = "";
        for(int i = idx + 1; i<text.length(); i++){
            if(text[i] != target){
                nextText += text[i];
            }
        }
        
        
        return target + smallestSubsequence(nextText);
    }
};


```
