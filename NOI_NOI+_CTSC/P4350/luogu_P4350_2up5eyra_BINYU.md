缩二度点和删孤点都不会导致其他点度数变化，所以：

1. 所有非二度点和非孤点都会被保留下来；
2. 孤点一定不会被保留；
3. 二度点被保留当且仅当最后被缩成自环。

考虑离线，按边权从小到大加边，第一条和第二条性质很好维护，第三条等价于每个独立的环会保留一个点，独立的环等价于连通块中每个点度数都为 $2$，并查集维护即可。

每删一个二度点会跟着删掉一条边，删孤点不会删除边，所以剩余边数也可以根据删除的二度点和孤点个数求出。

```
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5;
int n,m,q,cnt0,cnt2,d[N + 5];
struct edge
{
	int u,v,w;
	bool operator < (const edge &b)const
	{
		return w < b.w;
	}
}e[N + 5];
struct DSU
{
	int f[N + 5],cnt[N + 5];
	void init(int n)
	{
		for(int i = 1;i <= n;i++)f[i] = i,cnt[i] = 1;
	}
	int fnd(int x)
	{
		while(x != f[x])x = f[x] = f[f[x]];return x;
	}
	bool merge(int x,int y)
	{
		x = fnd(x);y = fnd(y);
		if(x == y)return 0;
		f[y] = x;cnt[x] += cnt[y];
		return 1;
	}
	void add(int u,int v) {cnt[fnd(u)] += v;}
	bool chk(int u){return !cnt[fnd(u)];}
}dsu;
pair <int,int> a[N + 5],ans[N + 5];
void add(int u)
{
	d[u]++;
	if(d[u] == 1)cnt0--;
	else if(d[u] == 2)dsu.add(u,-1),cnt2++;
	else if(d[u] == 3)dsu.add(u,1),cnt2--;
}
int main()
{
	scanf("%d %d",&n,&m);
	for(int i = 1;i <= m;i++)
		scanf("%d %d %d",&e[i].u,&e[i].v,&e[i].w);
	scanf("%d",&q);
	for(int i = 1;i <= q;i++)
		scanf("%d",&a[i].first),a[i].second = i;
	sort(a + 1,a + q + 1);
	sort(e + 1,e + m + 1);
	cnt0 = n;dsu.init(n);
	e[0].w = -1;
	for(int i = m,j = q;~i;i--)
	{
		while(j&&a[j].first > e[i].w)
			ans[a[j].second] = {n - cnt0 - cnt2,m - i - cnt2},j--;
		if(!i)break;
		if(dsu.fnd(e[i].u) == dsu.fnd(e[i].v))
		{
			if(dsu.chk(e[i].u))cnt2++;
		}
		else
		{
			if(dsu.chk(e[i].u))cnt2++;
			if(dsu.chk(e[i].v))cnt2++;
			dsu.merge(e[i].u,e[i].v);
		}
		add(e[i].u);add(e[i].v);
		if(dsu.chk(e[i].u))cnt2--;
	}
	for(int i = 1;i <= q;i++)
		cout<<ans[i].first<<" "<<ans[i].second<<"\n";
}
```
