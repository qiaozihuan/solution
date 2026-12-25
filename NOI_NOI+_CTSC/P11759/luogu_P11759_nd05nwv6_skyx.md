# P11759 [COTS 2014] 基因转换 / GTA-题解
练习如何乱搞和打暴力 \fd。
## 题目分析
### 暴力
考虑嗯搜。但是这个 bfs 状态好像有点多，对于 `每个分子包含小于等于 6 个字符` 的子任务，我们要深刻思考“为啥这里会有一个这样的子任务”，于是设计一个**和字符串长度有关**的减枝即可。

具体实现：
- 用 unordered_set 记录已访问过的字符串状态，并设置长度上限的剪枝（这里取 $9$ 可以通过）。
- 考虑两种状态的扩展：
  - 单变双：遍历每个字符，将其替换为对应的双字符。
  - 双变单：遍历相邻的两个字符，如果它们恰好属于映射表中的双字符组合，将其替换回单字符。

### 乱搞
发现字符串长度特别长，咋办？

充分发扬人类智慧，考虑利用一些转化，把字符串的长度缩小。

缩小到什么水平？发现 $\texttt{ACGT}$ 是缩小不了的，不如就缩小到 $4$ 吧。
- 事实上，这里缩小到的一个状态要满足，我由这个东西扩大扩大，能到达所有应该到达的字符串，也就是保证这两件事情的正确性：
  - 结果相同，一定能互相转换：这个很显然！
  - 能互相转换，最终结果一定相同：就是说对于俩能到一起的串，他们的四字符**代表**应当是一样的，为了解决这一点，我们可以按字典序从小到大选**代表**。

于是：
- 按字典序枚举所有长度为 $4$ 的字符串进行 BFS，对于搜到的所有长度为 $5$ 的字符串，把其**代表**都记录为这个四字符串。
- 处理输入时，每凑够 $5$ 个就查表替换成对应的四字符**代表**（不够就补全）。
- 比较各串的**代表**就可以。

## 代码实现
使用了格式化。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define db double
#define pii pair<int,int>
#define mp make_pair
#define fi first
#define se second
const int N = 120;
const int M = 8;

string str[N];
unordered_set<string> vis;
map<string, string> to;  // 五字符串 -> 四字符代表

const string one = "ACGT";
const string two[4] = {"TC", "AG", "CT", "GA"};

void bfs(string s) 
{
    string root = s;  // 本次搜索的四字符代表

    queue<string> q;
    q.push(s);
    vis.insert(s);

    while (!q.empty()) 
	{
        string s = q.front();
        q.pop();

        int len = s.size();
        
        // 记录五字符串所属的代表
        if (len == 5) to[s] = root;

        // 只有长度小于 M，才允许继续变长
        if (len < M) 
		{
            for (int i = 0; i < len; i++) 
			{
                int k = one.find(s[i]);

                string t = s.substr(0, i) + two[k] + s.substr(i + 1);

                if (vis.count(t) == 0) 
				{
                    vis.insert(t);
                    q.push(t);
                }
            }
        }

        // 两个字符变成一个
        for (int i = 0; i < len - 1; i++) 
		{
            for (int k = 0; k < 4; k++) 
			{
                if (s.substr(i, 2) == two[k]) 
				{
                    string t = s.substr(0, i) + one[k] + s.substr(i + 2);

                    if (vis.count(t) == 0) 
					{
                        vis.insert(t);
                        q.push(t);
                    }
                }
            }
        }
    }
}

signed main() 
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
    // 按字典序枚举所有四字符串，预处理代表
    for (char a : one) 
	{
        for (char b : one) 
		{
            for (char c : one) 
			{
                for (char d : one)
				 {
                    string s;
                    s += a;
                    s += b;
                    s += c;
                    s += d;
                    if (vis.count(s) == 0) 
					{
                        bfs(s);
                    }
                }
            }
        }
    }

    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) 
	{
        string s;
        cin >> s;

        // 短串先合法展开到长度 5
        while (s.size() < 5) 
		{
            int k = one.find(s[0]);
            s = two[k] + s.substr(1);
        }

        // 每凑齐五个字符，就查表压成四个
        string nw;
        for (char c : s) 
		{
            nw += c;
            if (nw.size() == 5) nw = to[nw];
        }
        str[i] = nw;
    }

    // 比较代表
    for (int i = 1; i <= n; i++) 
	{
        for (int j = 1; j <= n; j++) 
		{
            cout << (str[i] == str[j] ? '1' : '0');
        }
        cout << '\n';
    }

    return 0;
}
```
