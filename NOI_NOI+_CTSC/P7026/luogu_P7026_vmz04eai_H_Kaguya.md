萌新复健，这个题给人的感觉真的很怪啊。。。  

---

观察题目。树的最大匹配这个性质没有常见转化。  
不妨先考虑一下怎么求这个东西，顺带分析性质。  

$f_{i, 0/1}$ 表示 $i$ 这个节点是否向上与子树外的点匹配，在此情况下 $i$ 这个子树的最大匹配数。  
这就是一个简单的树上 DP 了。观察转移可以得到 $f_{i, 0} = f_{i, 1}$ 或者 $f_{i, 0} = f_{i, 1} + 1$。  
被孤立出来的点最好的情况下也只能产生 $1$ 的贡献。  
所以对于 $f_{i, 0} = f_{i, 1} + 1$ 的情况，让 $i$ 这个点在子树内匹配是不劣的。  

不妨将所有的连通块分为两种。  
一种是 $f_{i, 0} = f_{i, 1} + 1$，记为 $A$。  
另一种是 $f_{i, 0} = f_{i, 1}$，记为 $B$。  
另外，由于根节点不能再向上匹配，将 $1$ 所在的连通块也强制视为 $A$。  

我们发现，会有若干没有匹配的点。称为空点吧。  
所以一个朴素的想法就是，将 $B$ 的根全都连到空点上，即为最优。  

再考虑一个小问题，如果 $B$ 的数量大于空点呢。  
另外，$B$ 连通块内部也会产生空点。但限制是我们的链接不能成环。  

现在定义一个 $val$ 值，$val(i)$ 表示 $i$ 所在的子树内的空点个数。  
同时，目前只考虑由 $A$ 类型的树贡献的空点。  

当我们把一个 $val(i) > 0$ 的 $B$ 类型的树连到空点上时，$i$ 这棵树也就变成了 $A$ 的一部分，从而贡献出来自己的空点。  
所以这种情况下空点数量不减。  

只有当我们剩下的 $B$ 都是 $val = 0$ 的时候才可能出现没有空点的情况。  
直接连成一条链即可，贡献为数量的一半。  

其它的无关紧要的边全都连到 $1$ 上即可。  
以及，注意特判 $A$ 类连通块内一个空点都没有的情况。  
随便找个 $B$ 连通块，把根也当成空点就行了。

由于懒，实现的时候按着 $val$ 排了个序。  
~~但是真的跑的很快诶。~~  
其实只要把 $val = 0$ 的挑出来即可。  
复杂度 $O(n log n)$ 或者可以做到 $O(n)$。  

贴代码~
```cpp
#include <algorithm>
#include <stdio.h>
#include <vector>
#define sz 100005
using namespace std;
int n, ans;
vector<int> head[sz];
vector<int> root, del, undel, waste;
int fa[sz], dp[sz][2], siz[sz];
int read();
void dfs(int);
void redfs(int);
bool cmp(const int&, const int&);
int main()
{
	n = read(); root.push_back(1);
	for (int i = 2; i <= n; ++i)
	{
		fa[i] = read();
		if (fa[i] == 0)
			root.push_back(i);
		else
			head[fa[i]].push_back(i);
	}
	for (int i : root)
	{
		dfs(i); ans += dp[i][0];
		if (i == 1 || dp[i][0] == dp[i][1] + 1)
			del.push_back(i);
		else
			undel.push_back(i);
	}
	sort(undel.begin(), undel.end(), cmp);
	for (int i : del)
		redfs(i);
	if (dp[1][0] == dp[1][1])
		waste.push_back(1);
	if (waste.size() == 0 && undel.size())
	{
	    waste.push_back(undel.back());
	    redfs(undel.back());
	    undel.pop_back();
	}
	while (undel.size())
	{
		if (waste.size() == 0)
		{
			ans += undel.size() / 2;
			for (int i = 0; i < undel.size() - 1; ++i)
				fa[undel[i]] = undel[i + 1];
			break;
		}
		fa[undel.back()] = waste.back();
		waste.pop_back();
		redfs(undel.back());
		undel.pop_back(); ++ans;
	}
	printf ("%d\n", ans);
	for (int i = 2; i <= n; ++i)
		printf ("%d ", max(fa[i], 1));
	return 0;
}

int read()
{
	int x = 0;
	char c = getchar();
	while (c < '0') c = getchar();
	do {
		x = x * 10 + (c & 15);
		c = getchar();
	}while (c >= '0');
	return x;
}

void dfs(int a)
{
	int sum = 0, add = 0;
	siz[a] = 1;
	for (int i : head[a])
	{
		dfs(i); siz[a] += siz[i];
		sum += dp[i][0];
		add |= (dp[i][0] == dp[i][1]);
	}
	dp[a][1] = sum;
	dp[a][0] = sum + add;
}

void redfs(int a)
{
	bool add = (dp[a][0] == dp[a][1]);
	for (int i : head[a])
	{
		redfs(i);
		if (dp[i][0] == dp[i][1])
		{
			if (add)
				waste.push_back(i);
			add = true;
		}
	}
}

bool cmp(const int &a, const int &b)
{
	return siz[a] - dp[a][0] * 2 < siz[b] - dp[b][0] * 2;
}

```
