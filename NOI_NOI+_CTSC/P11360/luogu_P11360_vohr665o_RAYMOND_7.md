首先 $O(m)$ 的空间开不下。

其次，实测 $10^5$ 大小空 ```vector<int>``` 需要消耗 $2.5 MB$ 内存，非常不牛。

------------------------

## 做法

拉出一个生成树，在此基础上对于每个连通块，找出 $O(siz)$ 条有效路径覆盖树边，容易发现这些非树边应该不构成环，否则必然可以删去一条边并保持覆盖情况不变。

这样用两个并查集维护一下，只需要保留至多 $2n$ 条边，由于需要树上差分，稍微劣一些的实现是倍增求 $\text{LCA}$，空间复杂度 $O(n \log n)$，可以轻松通过。

代码供参考。

```cpp
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <string>
#include <iostream>
#include <vector>
#include <queue>
#include <cassert>

using namespace std;

#define PII pair<int,int>
#define x first
#define y second
#define For(i, l, r) for(int i = l; i <= r; i ++)
#define Rep(i, l, r) for(int i = l; i >= r; i --)

bool START;

void in(int &x)
{
	char c = getchar(); int op = 1;
	while(c > '9' || c < '0') op *= (c == '-' ? -1 : 1), c = getchar();
	for(x = 0; c >= '0' && c <= '9'; c = getchar()) x = x * 10 + c - '0'; x *= op;
}

const int N = 1e5 + 50;

int n, m, ff[N], tot, Fa[N], fa[18][N], dep[N], cf[N];
PII e[N];
int cnt, ee[N];
vector<int> G[N];

int find(int x) {return x == ff[x] ? x : ff[x] = find(ff[x]);}
int Find(int x) {return x == Fa[x] ? x : Fa[x] = Find(Fa[x]);}

void dfs(int u, int pa)
{
	for(int v : G[u]) if(v != pa)
	{
		fa[0][v] = u;
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}
}

int lca(int u, int v)
{
	if(dep[u] < dep[v]) swap(u, v);
	int d = dep[u] - dep[v];
	For(i, 0, 17) if(d >> i & 1) u = fa[i][u];
	if(u == v) return u;
	Rep(i, 17, 0) if(fa[i][u] != fa[i][v]) u = fa[i][u], v = fa[i][v];
	return fa[0][u];
}

void Dfs(int u, int pa)
{
	for(int v : G[u]) if(v != pa)
	{
		Dfs(v, u);
		cf[u] += cf[v];
	}
	if(pa && !cf[u]) ee[++ cnt] = u;
}

bool ENDPOS = 0;
int main()
{
	in(n); in(m);
	For(i, 1,  n) ff[i] = Fa[i] = i;
	while(m --)
	{
		int u, v; in(u); in(v);
		if(find(u) != find(v))
		{
			G[u].push_back(v); G[v].push_back(u);
			ff[find(u)] = find(v);
		}
		else if(Find(u) != Find(v))
		{
			Fa[Find(u)] = Find(v);
			e[++ tot] = {u, v};
		}
	}
	For(i, 1, n) if(find(i) == i) dfs(i, 0);
	For(i, 1, 17) For(u, 1, n) fa[i][u] = fa[i - 1][fa[i - 1][u]];
	For(i, 1, tot)
	{
		int u = e[i].x, v = e[i].y;
		cf[u] ++; cf[v] ++; cf[lca(u, v)] -= 2;
	}
	For(i, 1, n) if(find(i) == i) Dfs(i, 0);
	For(i, 1, cnt) printf("%d %d\n", fa[0][ee[i]], ee[i]);
	cerr << (&ENDPOS - &START) * 1.0 / 1024 / 1024 << endl;
	return 0;
}
```
