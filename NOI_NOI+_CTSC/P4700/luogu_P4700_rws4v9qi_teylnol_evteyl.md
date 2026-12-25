介绍一种最无脑方法。

首先对进行一次强连通分量缩点，得到一个拓扑图，然后对每一个节点建立一个 bitset，表示可以到达的东边的点，接下来在反图上跑一个拓扑排序就可以了。

但这样直接实现空间会爆炸，考虑优化。把东边的点分成几组，每一组跑一次拓扑排序，用时间换空间。当设置每 $k$ 个点分为一组跑，时间复杂度为 $O\left(\frac{n^2m}{k}\right)$，但因为 bitset 的常数优化勉强能过。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 3e5 + 5, M = 4e6 + 5, T = 1024;

int n, m, A, y[N];
int ep[N], wp[N], ec, wc;
int la[N], h[N], ne[M], en[M], idx;
int dfn[N], low[N], dfst;
int sta[N], tt;
bool insta[N];
int scc, bel[N];
bitset<T> f[N];
int res[N];

bool cmp(int i, int j) {return y[i] > y[j];}

void add(int la[], int a, int b)
{
	ne[ ++ idx] = la[a];
	la[a] = idx;
	en[idx] = b;
}
void tarjan(int u)
{
	dfn[u] = low[u] = ++ dfst;
	insta[sta[ ++ tt] = u] = true;
	for(int i = la[u]; i; i = ne[i])
	{
		int v = en[i];
		if(!dfn[v])
		{
			tarjan(v);
			low[u] = min(low[u], low[v]);
		}
		else if(insta[v]) low[u] = min(low[u], dfn[v]);
	}
	if(low[u] == dfn[u])
	{
		scc ++ ;
		int v;
		do{
			insta[v = sta[tt -- ]] = false;
			bel[v] = scc;
		}while(v != u);
	}
}

int main()
{
	scanf("%d%d%d%*d", &n, &m, &A);
	for(int i = 1; i <= n; i ++ )
	{
		int x;
		scanf("%d%d", &x, &y[i]);
		if(x == 0) wp[wc ++ ] = i;
		if(x == A) ep[ec ++ ] = i;
	}
	sort(wp, wp + wc, cmp);
	for(int i = 1; i <= m; i ++ )
	{
		int a, b, t;
		scanf("%d%d%d", &a, &b, &t);
		if(t == 1) add(la, a, b);
		else add(la, a, b), add(la, b, a);
	}
	
	for(int i = 1; i <= n; i ++ )
		if(!dfn[i])
			tarjan(i);
	
	for(int i = 1; i <= n; i ++ )
		for(int j = la[i]; j; j = ne[j])
		{
			int u = bel[i], v = bel[en[j]];
			if(u != v) add(h, v, u);
		}
	
	for(int i = 0; i < ec; i += T)
	{
		memset(f, 0, sizeof f);
		for(int j = 0; j < min(ec - i, T); j ++ ) f[bel[ep[i + j]]].set(j);
		for(int j = 1; j <= scc; j ++ )
			for(int k = h[j]; k; k = ne[k])
				f[en[k]] |= f[j];
		for(int j = 0; j < wc; j ++ ) res[j] += f[bel[wp[j]]].count();
	}
	
	for(int i = 0; i < wc; i ++ ) printf("%d\n", res[i]);
	
	return 0;
}
```

数据加强了请联系我撤下题解。
