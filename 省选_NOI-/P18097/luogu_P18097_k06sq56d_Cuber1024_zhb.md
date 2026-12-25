> 给定长度为 $n$ 的 01 序列 $A, B$，以及 $m$ 个区间 $[l_i, r_i]$，对于每个 $i \in [1, m]$，求：
>
> > 可以选择若干次区间 $j \neq i$，并且将 $A_{[l_j, r_j]}$ 的所有元素反转。问是否能将 $A$ 变成 $B$。

根据异或的性质，考虑构造 $C = A \oplus B$，这样我们只需要从全 $0$ 串构造出 $C$ 就行了。

再求出 $C$ 的差分串 $D$，这样所有 $[l, r]$ 都能转化成对 $l-1$ 和 $r$ 两个位置取反。

考虑图论建模。对于每个区间 $[l, r]$，建边 $l - 1 \leftrightarrow r$。整张图中含义是，对于任意一条边 $u \leftrightarrow v$，只能 $D_u$ 和 $D_v$ 两个一起反转。

先考虑不删边的情况。对于每一个连通块，我们可以发现，只要这个连通块所对应的 $D$ 串中的值中，$1$ 的个数是偶数个，那么一定有解。因为我们一定可以找到一条路径，将分散的 $1$ 点传到一起，然后再同一条边上将其反转。反之，若是奇数个，则无解，因为一定有一个消不掉。

如果整张图上存在一个连通块是无解的，那么后面所有的询问都是无解的。

那么，对于删边的情况，也就比较简单了。如果这一条边不是割边，那么删掉它不会改变连通性，因此一定有解。如果这条边是割边，那么我们要查询将这条边断掉之后两边分别 $1$ 的个数的奇偶性。实现的时候，只要再跑 tarjan 的同时，维护 dfs 生成树的 $1$ 个数奇偶性就可以了。如果一条边的儿子在原图中作为根的子树的 $1$ 的个数是偶数，则另外一边一定也是偶数。

::::success[AC CODE]
```cpp
#include<iostream>
#include<vector>
using namespace std;
const int N = 2e5+5;
struct node
{
	int to, id, nxt;
}edg[N << 1];
int head[N], cnt;
bool iscut[N << 1];
bool a[N];
void add(int x, int y, int z)
{
	edg[cnt] = (node){y, z, head[x]};
	head[x] = cnt++;
}
bool vis[N];
bool dfs(int id)
{
	bool res = a[id];
	vis[id] = 1;
	int i, to;
	for(i = head[id]; i; i = edg[i].nxt)
	{
		to = edg[i].to;
		if(!vis[to])
			res ^= dfs(to);
	}
	return res;
}
int dfn[N], low[N], c;
int fa[N];
bool sum[N];
void tarjan(int id, int from)
{
	low[id] = dfn[id] = ++c;
	sum[id] = a[id];
	int i, to;
	for(i = head[id]; i; i = edg[i].nxt)
	{
		if(i == (from ^ 1))
			continue;
		to = edg[i].to;
		if(!dfn[to])
		{
			fa[to] = id;
			tarjan(to, i);
			sum[id] ^= sum[to];
			low[id] = min(low[id], low[to]);
		}
		else if(dfn[to] < dfn[id])
			low[id] = min(low[id], dfn[to]);
	}
	if(low[id] == dfn[id] && from != 0)
		iscut[from] = iscut[from^1] = 1;
}
bool ans[N];
int main()
{
	int t, n, m, i, j, to, l, r;
	char x;
	cin >> t;
	while(t--)
	{
		cin >> n >> m;
		cnt = 2;
		c = 0;
		for(i = 0; i <= n; i++)
			head[i] = vis[i] = dfn[i] = low[i] = fa[i] = sum[i] = 0;
		for(i = 1; i <= m; i++)
			ans[i] = 0;
		for(i = 1; i <= 2 * m + 1; i++)
			iscut[i] = 0;
		for(i = 1; i <= n; i++)
		{
			cin >> x;
			a[i] = x - '0';
		}
		for(i = 1; i <= n; i++)
		{
			cin >> x;
			a[i] ^= x - '0';
		}
		a[0] = 0;
		a[n+1] = 0;
		for(i = 0; i <= n; i++)
			a[i] = a[i] ^ a[i+1];
		for(i = 1; i <= m; i++)
		{
			cin >> l >> r;
			add(l-1, r, i);
			add(r, l-1, i);
		}
		for(i = 0; i <= n; i++)
		{
			if(!vis[i])
			{
				if(dfs(i))
				{
					for(i = 1; i <= m ;i++)
						cout << 0;
					cout << endl;
					m = -1;
					break;
				}
			}
		}
		if(m == -1)
			continue;
		for(i = 0; i <= n; i++)
		{
			if(!dfn[i])
			{
				tarjan(i, 0);
			}
		}
		for(i = 0; i <= n; i++)
		{
			for(j = head[i]; j; j = edg[j].nxt)
			{
				to = edg[j].to;
				if(i > to)
					continue;
				if(!iscut[j])
					ans[edg[j].id] = 1;
				else
				{
					if(fa[i] == to)
					{
						ans[edg[j].id] = !sum[i];
					}
					else
					{
						ans[edg[j].id] = !sum[to];
					}
				}
			}
		}
		for(i = 1; i <= m; i++)
			cout << ans[i];
		cout << endl;
	}
	return 0;
 } 
``````
::::
