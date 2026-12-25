校测搬了这题。看了题解区发现都是哈希？

这道题难点在于合并，而且有多个图。考虑倒着进行这些操作，每次操作就是分裂操作，并且直接分裂即可，不用考虑那么多。

两个点在一个集合的前提是两个点在每个图都连通。

对于分裂，可以使用启发式分裂（~~合并~~）的思想，只处理被分裂的两部分中小的那部分。具体实现可以维护两个值 $id_i$ 和 $siz_i$，分别代表第 $i$ 个点所在的集合，第 $i$ 个集合的大小。然后对于小的部分所在的集合的大小减少并维护答案，然后再新建一些集合，如果两个在小的部分的点原来在同一个集合，那么现在也放在一个集合。

但是最终状态计算起来比较麻烦，可以直接让每个图的联通块之间连边，也就是让它们在同一个集合，然后再分裂即可。总时间复杂度 $O(dn\log n)$。

Code:
```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
#pragma GCC optimize(3, "Ofast", "inline")
#define N 2000010
#define M 10000010
#define p(a,b) ((a - 1) * n + b)
using namespace std;
int d, n, m;
int f[N], siz[N];
int sta[N], top, ans, res[N];
int id[N], tot = 0, si[M], num[M], las[M];
vector<int>ch[N], w[N];
int getfa(int x)
{
	if(f[x] == x)return x;
	return f[x] = getfa(f[x]);
}
void dfs(int now, int c, int k)
{
	w[c].push_back(now - (k - 1) * n);
	for(int &to : ch[now])
		dfs(to, c, k);
}
int main()
{
	scanf("%d%d%d", &d, &n, &m);
	for(int i = 1; i <= n * d; i++)f[i] = i, siz[i] = 1;
	for(int i = 1; i <= m; i++)
	{
		int u, v, k;
		scanf("%d%d%d", &u, &v, &k);
		u = getfa(p(k, u));
		v = getfa(p(k, v));
		if(u == v)continue;
		if(siz[u] < siz[v])swap(u, v);
		f[v] = u;
		siz[u] += siz[v];
		ch[u].push_back(v);
		dfs(v, i, k);
	}
	int tm = m;
	for(int i = 1; i <= d; i++)
	{
		top = 0;
		for(int j = 1; j <= n; j++)
			if(f[p(i, j)] == p(i, j))
			{
				sta[++top] = p(i, j);
			}
		for(int j = 1; j < top; j++)
		{
			tm++;
			int u = sta[j], v = sta[j + 1];
			u = getfa(u);
			v = getfa(v);
			if(siz[u] < siz[v])swap(u, v);
			f[v] = u;
			siz[u] += siz[v];
			ch[u].push_back(v);
			dfs(v, tm, i);
		}
	}
	for(int i = 1; i <= n; i++)id[i] = 1;
	ans = n * n;
	si[1] = n;
	tot = 1;
	for(int i = tm; i; i--)
	{
		res[i] = ans;
		top = 0;
		for(int &to : w[i])
		{
			ans -= si[id[to]] * 2 - 1;
			si[id[to]]--;
			num[id[to]]++;
		}
		for(int &to : w[i])
		{
			if(!num[id[to]])
			{
				id[to] = las[id[to]];
				continue;
			}
			tot++;
			las[id[to]] = tot;
			si[tot] = num[id[to]];
			ans += si[tot] * si[tot];
			num[id[to]] = 0;
			id[to] = tot;
		}
	}
	for(int i = 1; i <= m; i++)printf("%d\n", res[i]);
	return 0;
}
```
