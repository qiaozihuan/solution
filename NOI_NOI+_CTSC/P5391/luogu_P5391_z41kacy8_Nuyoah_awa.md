### 题目大意

按照 dfs 序给出一个森林，对于每个结点，求根节点到这个点的路径上所有物品做完全背包的最大价值。

### 题目分析

首先来想暴力，由于每个点到根节点的路径是唯一的，所以每个点的背包都可以由父亲的值继承下来。

所以暴力 dp 即可，时间复杂度是 $\mathcal O(q \times V)$ 的。

但是紫题怎么可能这么简单……

仔细一想发现空间复杂度不太对，因为每个点都开一个 dp 数组也是 $(q \times V)$ 的。

然后就想能否把这个空间降下去。想到完全背包优化空间就是将数组滚动起来，从而降掉一维，但是考虑到这道题每个 dp 状态组都可能有很多个后继状态，所以不可能单纯滚动，但是延续思想就是将一些状态用重复用一部分数组。

然后就想到了树剖的思想和部分结论，重链剖分中，每条路径都至多被划分为 $\log n$ 个重链，所以理论上我们只需要开 $\log n$ 维的 dp 数组即可。

具体实现就是对于每个节点，首先留下一棵子树，对于其他每一棵子树新开一维继续做 dp，然后会发现，对于一棵子树都做完 dp 后，新开的这一维以及之后的维都没有用了（即不会再产生后继状态了），所以其他子树也可以用刚开的这一维继续 dp，对于最开始剩的那一棵子树，我们发现当前这一维也已没用，这棵子树用这一维继续 dp 即可。方便起见，这课留下的子树都留重子节点即可（其他节点也行，这样好写）。

所以空间复杂度是 $(V \log q)$ 的，时间仍是 $\mathcal O(q\times V)$。

ps：注意，有可能是森林，所以可能要 dfs 多次。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>

using namespace std;

const int N = 1e5 + 5;
int n, v, sz[N], fa[N], hs[N], dfsid, vol[N], val[N], now, f[20][N], g[N], id[N];
string opt;
bool cnt[N];
vector <int> e[N];

void dfs1(int x)
{
    sz[x] = cnt[x] = 1;
    for(int i = 0;i < e[x].size();i++)
    {
        if(e[x][i] == fa[x]) continue;
        dfs1(e[x][i]);
        sz[x] += sz[e[x][i]];
        if(sz[e[x][i]] > sz[hs[x]]) hs[x] = e[x][i];
    }
}

void dfs2(int x, int y, int lst)
{
    for(int i = 0;i <= v;i++)
    {
    	f[y][i] = f[lst][i];
    	if(i >= vol[x])
    		f[y][i] = max(f[y][i], f[y][i-vol[x]] + val[x]);
    	g[x] = max(g[x], f[y][i]);
	}
    for(int i = 0;i < e[x].size();i++)
    {
        if(e[x][i] == fa[x] || e[x][i] == hs[x]) continue;
        dfs2(e[x][i], y+1, y);
    }
    if(hs[x])
    	dfs2(hs[x], y, y);
}

int main()
{
	scanf("%d %d", &n, &v);
	for(int i = 1;i <= n;i++)
	{
		cin >> opt;
		if(opt == "add")
		{
			fa[++dfsid] = now;
			now = dfsid;
			e[fa[now]].push_back(now);
			scanf("%d %d", &vol[now], &val[now]);
		}
		else if(opt == "erase")
		{
			now = fa[now];
		}
		id[i] = now;
	}
	for(int i = 1;i <= dfsid;i++)
		if(!cnt[i])
			dfs1(i), dfs2(i, 1, 0);
	for(int i = 1;i <= n;i++)
		printf("%d\n", g[id[i]]);
	return 0;
}
```
