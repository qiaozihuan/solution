## Problem

> 给定 $n$ 种商品的原价和需求量，以及 $k$ 种优惠方案，每种方案形如 $(A,B,P)$，表示购买 $A$ 后可以以 $P$ 的价格购买 $B$，问购买需求数量的商品最小代价。

## Solution

$(A,B,P)$ 的形式，很容易令人想到连一条 $A$ 到 $B$ 的有向边，代价为 $P$。  
然后每个物品的原价看做虚拟源点向其连边，就立马能想到是最小树形图了。  
求解套朱刘算法即可，关键在于建图。  
原价如上所说，直接虚拟源点向物品连边，优惠可看做一条有向边。  
但是这样有一个问题，就是说我们不能考虑到需求量了。于是，考虑拆点，将一个物品拆成两个点，一个表示买一个，另一个表示买剩下 $need(i)-1$ 个。
然后虚拟源点向这两个点分别连边权为 $price_i$ 和 $(need(i)-1)\times price_i$ 的边即可。  
优惠方案就是分类讨论一下 $A,B$ 的需求量（$A$ 表示买一个，$A'$ 表示买剩下 $need(A)-1$ 个）：
* 当 $need(A)>0,need(B)>0$ 时，更新 $A$ 到 $B$ 的边，边权为 $P$。
* 当 $need(A)>1,need(B)>0$ 时，更新 $A'$ 到 $B$ 的边，边权为 $P$。
* 当 $need(A)>0,need(B)>1$ 时，更新 $A$ 到 $B'$ 的边，边权为 $P\times (need(B)-1)$，表示买 $need(B)-1$ 件乘上优惠价。
* 当 $need(A)>1,need(B)>1$ 时，更新 $A'$ 到 $B'$ 的边，边权为 $P\times (need(B)-1)$。

最后跑朱刘算法即可。

## Code

注意动态赋点的编号比较好，不然比较麻烦。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1010, inf = 0x3f3f3f3f;

int n, m;
int need[N], pre[N];
double d[N][N], rd[N][N];
int dfn[N], low[N], time_stamp;
int scc_cnt, id[N];
int stk[N], top;
bool in_stk[N];

void tarjan(int u)
{
	dfn[u] = low[u] = ++ time_stamp;
	stk[ ++ top] = u, in_stk[u] = true;
	int j = pre[u];
	if (!dfn[j])
	{
		tarjan(j);
		low[u] = min(low[u], low[j]);
	}
	else if (in_stk[j]) low[u] = min(low[u], dfn[j]);
	if (dfn[u] == low[u])
	{
		scc_cnt ++ ;
		int y;
		do {
			y = stk[top -- ];
			id[y] = scc_cnt;
			in_stk[y] = false;
		} while (y != u);
	}
}

double solve()
{
	double res = 0;
	while (true)
	{
		for (int i = 1; i <= n; i ++ )
		{
			pre[i] = i;
			for (int j = 1; j <= n; j ++ )
				if (d[pre[i]][i] > d[j][i]) 
					pre[i] = j;
		}
		memset(dfn, 0, sizeof dfn);
		memset(low, 0, sizeof low);
		time_stamp = scc_cnt = 0;
		for (int i = 1; i <= n; i ++ )
			if (!dfn[i]) tarjan(i);
		if (scc_cnt == n)
		{
			for (int i = 2; i <= n; i ++ ) res += d[pre[i]][i];
			break;
		}
		for (int i = 2; i <= n; i ++ )
			if (id[i] == id[pre[i]]) res += d[pre[i]][i];
		for (int i = 1; i <= scc_cnt; i ++ ) 
			for (int j = 1; j <= scc_cnt; j ++ )
				rd[i][j] = inf;
		for (int i = 1; i <= n; i ++ )
			for (int j = 1; j <= n; j ++ )
				if (d[i][j] < inf && id[i] != id[j])
				{
					int a = id[i], b = id[j];
					if (id[j] != id[pre[j]]) rd[a][b] = min(rd[a][b], d[i][j]);
					else rd[a][b] = min(rd[a][b], d[i][j] - d[pre[j]][j]); 
				}
		n = scc_cnt;
		memcpy(d, rd, sizeof rd);
	}
	
	return res;
}

int idx = 1;
int ID[N];

signed main()
{
	cin >> n;
	for (int i = 1; i <= n * 2 + 1; i ++ )
		for (int j = 1; j <= n * 2 + 1; j ++ ) 
			d[i][j] = inf;
	for (int i = 1; i <= n; i ++ )
	{
		double x;
		cin >> x >> need[i];
		if (!need[i]) continue;
		if (!ID[i]) ID[i] = ++ idx;
		d[1][ID[i]] = min(d[1][ID[i]], x);
		if (need[i] > 1) 
		{
			if (!ID[i + n]) ID[i + n] = ++ idx;
			d[1][ID[i + n]] = min(d[1][ID[i + n]], (double)(need[i] - 1) * x);
		}
	}
	cin >> m;
	while (m -- )
	{
		int a, b;
		double x;
		cin >> a >> b >> x;
		if (need[a] && need[b]) d[ID[a]][ID[b]] = min(d[ID[a]][ID[b]], x);
		if (need[a] > 1 && need[b]) d[ID[a + n]][ID[b]] = min(d[ID[a + n]][ID[b]], x);
		if (need[a] && need[b] > 1) d[ID[a]][ID[b + n]] = min(d[ID[a]][ID[b + n]], x * (need[b] - 1));
		if (need[a] > 1 && need[b] > 1) d[ID[a + n]][ID[b + n]] = min(d[ID[a + n]][ID[b + n]], x * (need[b] - 1));
	}
	n = idx;
	
	printf("%.2lf\n", solve());
	
	return 0;
}
```
