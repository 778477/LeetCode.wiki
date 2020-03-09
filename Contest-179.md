|Rank|Score|Finish Time|Q1(3)|Q2(4)|Q3(5)|Q4(6)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|570/9847|18|1:03:24|0:04:17|0:09:18|0:32:16|1:03:24|

这期题略水，没啥好写的。
看了一下往期的总结，还是写一写吧。保持总结也是挺好的。
这次是比较顺利的一次`Contest`，发挥正常，没卡题。


## [1374. Generate a String With Characters That Have Odd Counts](https://leetcode.com/contest/weekly-contest-179/problems/generate-a-string-with-characters-that-have-odd-counts/)

> Given an integer n, return a string with n characters such that each character in such string occurs an odd number of times.

> The returned string must contain only lowercase English letters. If there are multiples valid strings, return any of them.  

题目大意：给定整数n，要求构建一个长度为n的字符串。其中要求每个字符出现奇数次。

解题思路：直接构造即可。我们只需要使用`ab`这两个字符，如果
1. n为奇数，则全部使用字符`a`
2. n为偶数，则使用n-1个字符`a`来满足奇数条件限制，再使用1个字符`b`

```C++
class Solution {
public:
    string generateTheString(int n) {
        string ans = "";
        int len = n&0x01 ? n : n-1;
        ans += string(len, 'a');
        if(n != len) ans += string(1, 'b');
        return ans;
    }
};
```

## [1375. Bulb Switcher III](https://leetcode.com/contest/weekly-contest-179/problems/bulb-switcher-iii/)

> There is a room with n bulbs, numbered from 1 to n, arranged in a row from left to right. Initially, all the bulbs are turned off.

> At moment k (for k from 0 to n - 1), we turn on the light[k] bulb. A bulb change color to blue only if it is on and all the previous bulbs (to the left) are turned on too.

> Return the number of moments in which all turned on bulbs are blue.

题目大意：房间里有n盏灯，标号1-n水平排列成一排。一开始，灯都是灭着的。
给出每盏灯的点亮时刻。我们定义如果在点亮某盏灯时，它左边的灯也同时处于点亮状态，则颜色变更为蓝色。问在这个点亮时刻序列里，有多少次蓝灯？

解题思路：在每次点亮时，查询一下是否满足前缀和相同即可。

```C++
class Solution {
public:
    int numTimesAllBlue(vector<int>& light) {
        int ans = 0, sum = 0;
        for(int i = 1; i<=light.size(); i++) {
            sum += (i - light[i-1]);
            if(sum == 0) ++ans;
        }
        
        return ans;
    }
};
```

## [1376. Time Needed to Inform All Employees](https://leetcode.com/contest/weekly-contest-179/problems/time-needed-to-inform-all-employees/)

> A company has n employees with a unique ID for each employee from 0 to n - 1. The head of the company has is the one with headID.

> Each employee has one direct manager given in the manager array where manager[i] is the direct manager of the i-th employee, manager[headID] = -1. Also it's guaranteed that the subordination relationships have a tree structure.

> The head of the company wants to inform all the employees of the company of an urgent piece of news. He will inform his direct subordinates and they will inform their subordinates and so on until all employees know about the urgent news.

> The i-th employee needs informTime[i] minutes to inform all of his direct subordinates (i.e After informTime[i] minutes, all his direct subordinates can start spreading the news).

> Return the number of minutes needed to inform all the employees about the urgent news.


题目大意：公司有n个雇员，每个雇员有一个唯一的`ID`，从0到n-1。给定`headID`来表示公司首脑的`ID`。每个雇员有自己的主管，我们定义公司首脑的主管ID为`-1`，即不存在。首脑想要传达信息到公司的每一位雇员，规定信息只能一级一级传递，即雇员信息只能来自于他的主管，自此类推。我们给出各个雇员的主管信息`manager array`和雇员传递信息所需要花费的时间`inform time`。求需要让公司所有雇员得到信息的时间是多少？

解题思路：首脑 -> 一级主管 -> 二级主管 -> 雇员，是一张有向图的关系。我们使用`BFS`来遍历和维护每位雇员得到信息时的时间花费，返回最终最大值即可。

```C++
class Solution {
public:
    int numOfMinutes(int n, int headID, vector<int>& manager, vector<int>& informTime) {
        int ans = 0;
        unordered_map<int, vector<int>> edge;
        for(int i = 0; i<manager.size(); i++) {
            if(manager[i] == -1) continue;
            edge[manager[i]].push_back(i);
        }
        queue<pair<int, int>> q;
        q.push({headID, 0});
        while(!q.empty()) {
            int sz = q.size();
            while(sz--) {
                auto now = q.front();
                q.pop();
                ans = max(ans, now.second);
                for(auto next : edge[now.first]) {
                    q.push({next, now.second + informTime[now.first]});
                }
            }
        }
        
        return ans;
    }
};
```

## [1377. Frog Position After T Seconds](https://leetcode.com/contest/weekly-contest-179/problems/frog-position-after-t-seconds/)

> Given an undirected tree consisting of n vertices numbered from 1 to n. A frog starts jumping from the vertex 1. In one second, the frog jumps from its current vertex to another unvisited vertex if they are directly connected. The frog can not jump back to a visited vertex. In case the frog can jump to several vertices it jumps randomly to one of them with the same probability, otherwise, when the frog can not jump to any unvisited vertex it jumps forever on the same vertex. 

> The edges of the undirected tree are given in the array edges, where edges[i] = [fromi, toi] means that exists an edge connecting directly the vertices fromi and toi.

> Return the probability that after t seconds the frog is on the vertex target.

题目大意：
给定一棵有n个节点的树和节点和节点之前的连通关系`edges`，一只青蛙在节点1开始起跳，在每一秒，青蛙会任意跳向与当前节点连通的节点。

**我们规定青蛙不会跳向之前的位置。如果青蛙当前所在节点无法进行跳跃，则停留在目前节点。**

给定时间`t`和目标节点`target`，求`t`秒之后，青蛙在目标节点的概率。

解题思路：
`BFS`即可，一个三元组维护当前节点的`{position,time,probability}`。根据无向图进行题意进行遍历。

注：`auto`解包元组，是`C++17`的标准。

如果使用`clang++`编译，需要指定`-std=c++17`编译项

```C++

class Solution {
  public:
	double frogPosition(int n, vector<vector<int>> &edges, int t, int target) {
		unordered_map<int, vector<int>> mp;
        // 无向图，记录双边
		for (auto &e : edges) {
			mp[e[0]].push_back(e[1]);
			mp[e[1]].push_back(e[0]);
		}
		vector<bool> vis(n + 5, false);
		queue<tuple<int, int, double>> q;
		q.push({1, 0, 1.0});
		vis[1] = true;
		while (!q.empty()) {
			auto [p, step, prob] = q.front();
			q.pop();
			// 超过t时刻，忽略
			if (step > t) {
				continue;
			}
            // 满足终止条件，返回概率
			if (p == target && step == t) {
				return prob;
			}
            // 统计当前可达的下一站节点数
			int nextCnt = 0;
			for (int &next : mp[p]) {
				if (!vis[next])
					++nextCnt;
			}
            // 如果没有可达的站点，则保留概率停留在目前节点
			if (!nextCnt) {
				q.push({p, step + 1, prob});
				continue;
			}
            // 按照当前prob*1.0/nextCnt的概率跳往下一个节点
			for (int next : mp[p]) {
				if (!vis[next]) {
					vis[next] = true;
					q.push({next, step + 1, prob * 1.0 / nextCnt});
				}
			}
		}
        // 如果从起点无法到达终点，则返回0.0概率
		return 0.0;
	}
};

```

 