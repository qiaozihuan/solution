# 题解：P4065 [JXOI2017] 颜色

图论建模新做法！

## 思路

我们发现这个限制条件可以转化为一个非空区间内的所有颜色都只在这一区间内出现过。

这个限制就很图论建模。一条有向边 $(u,v)$ 表示 $u$ 位置被取了，那么 $v$ 位置也必须取。

很明显，一个位置 $u$ 所需要连边的是 $a_u$ 最早出现的位置到最晚出现的位置的区间。

然后非常暴力地套路地用上线段树优化建图与 tarjan 缩点。

很明显有线段树建图造成的虚点组成的 SCC 是没有意义的，直接删掉。

剩下的每个 SCC 都代表着原序列内的一个无法拆分为两个合法区间的合法区间。

然后我们考察一下这种无法拆分的合法区间的性质：

1. 所有合法区间都可以由若干个首位相连的这种区间组成
2. 这种区间要么严格包含（端点不重），要么不交。

这就给了我们一个很好的统计思路，这些区间一定可以首尾相连连乘若干条链，而最终答案就是：

$$
\sum \frac{len(len+1)}{2}
$$

其中 $len$ 表示链长。

## AC code

因为缩点后的节点数和线段树优化建图的边数严重跑不满，所以跑的还挺快。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,a[300005],st[300005],ed[300005],ls[1200005],rs[1200005],rt,tot;
int dfn[1200005],low[1200005],sta[1200005],tp,scc[1200005],num,cnt;
int l[1200005],r[1200005],rnk[300005];
bool in_q[1200005],vis[1200005];
vector<int> g[1200005];
void build(int pl,int pr,int &p)
{
	if(pl == pr)
	{
		p = pl;
		return;
	}
	p = ++tot;
	int mid = (pl+pr)/2;
	build(pl,mid,ls[p]);
	build(mid+1,pr,rs[p]);
	g[p].push_back(ls[p]);
	g[p].push_back(rs[p]);
}
void connect(int l,int r,int pl,int pr,int p,int u)
{
	if(l <= pl && pr <= r)
	{
		g[u].push_back(p);
		return;
	}
	int mid = (pl+pr)/2;
	if(l <= mid) connect(l,r,pl,mid,ls[p],u);
	if(mid+1 <= r) connect(l,r,mid+1,pr,rs[p],u);
}
void tarjan(int u)
{
	dfn[u] = low[u] = ++num;
	sta[++tp] = u;
	in_q[u] = true;
	for(int v : g[u])
	{
		if(!dfn[v])
		{
			tarjan(v);
			low[u] = min(low[u],low[v]);
		}
		else if(in_q[v]) low[u] = min(low[u],dfn[v]);
	}
	if(low[u] == dfn[u])
	{
		cnt++;
		do{
			scc[sta[tp]] = cnt;
			in_q[sta[tp]] = false;
		}while(sta[tp--] != u);
	}
}
void init()
{
	num = cnt = 0;
	const int MAXN = 1200000;
	for(int i = 1; i <= min(4*n+5,MAXN); i++)
	{
		vis[i] = in_q[i] = false;
		r[i] = dfn[i] = low[i] = scc[i] = 0;
		g[i].clear();
		l[i] = n+1;
	}
	for(int i = 1; i <= n+1; i++) rnk[i] = 0;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> t;
	while(t--)
	{
		cin >> n;
		init();
		for(int i = 1; i <= n; i++) st[i] = n+1,ed[i] = 0;
		for(int i = 1; i <= n; i++)
		{
			cin >> a[i];
			st[a[i]] = min(st[a[i]],i);
			ed[a[i]] = max(ed[a[i]],i);
		}
		tot = n;
		build(1,n,rt);
		for(int i = 1; i <= n; i++) connect(st[a[i]],ed[a[i]],1,n,rt,i);
		tarjan(rt);
		for(int i = 1; i <= n; i++) l[scc[i]] = min(l[scc[i]],i),r[scc[i]] = max(r[scc[i]],i);
//		for(int i = 1; i <= cnt; i++) cout << scc[i] << " " << l[i] << " " << r[i] << endl;
//		cout << endl;
		for(int i = 1; i <= cnt; i++)
		{
			if(l[i] <= n) rnk[l[i]] = i;
		}
		long long ans = 0;
		for(int i = 1; i <= n; i++)
		{
			if(vis[rnk[i]]) continue;
			int p = rnk[i],len = 0;
			while(p)
			{
//				cout << p << " " << l[p] << " " << r[p] << endl;
				vis[p] = true;
				len++;
				p = rnk[r[p]+1];
//				if(len > 10) return 0;
			}
			ans += 1ll*len*(len+1)/2;
		}
		cout << ans << '\n';
	}
	return 0;
}
```
