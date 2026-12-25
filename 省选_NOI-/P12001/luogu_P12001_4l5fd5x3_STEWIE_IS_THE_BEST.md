给出一个与官方题解不一样的做法。

直接对每一个结点的值进行试除法分解质因数，然后将该节点的质因子用 bitset 来储存。然后采用树链剖分＋线段树实现在线查询即可。

看了一下已经发布的题解，发现与一楼二楼两位大哥的思路大同小异，那么具体实现就不细讲了（求放过 orz


```cpp
#include<bits/stdc++.h>
#define int long long
#define ls p<<1
#define rs (p<<1|1)
using namespace std;
constexpr int N=1e5+10;
vector<int> g[N];
int prime[N],e,loc[N];
int n,q;
int siz[N],son[N],f[N],top[N],id[N],dep[N],num;
bool vis[N]={1,1};
bitset<10010> t[N<<2],b[N],c[N];

void dfs1(int x,int fa);
void dfs2(int x,int tp);
void build(int p,int l,int r);
void isPrime();
bitset<10010> query(int x,int y,int p,int l,int r);
bitset<10010> get_num(int x,int y);

signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> q;
	isPrime();
	for (int i=1;i<=n;++i)
	{
		int x;
		cin >> x;
		for (int j=1;prime[j]*prime[j]<=x;++j)
		{
			if (x%prime[j] == 0)
			{
				c[i].set(j);
				while (x%prime[j] == 0)
					x /= prime[j];
			}
		}
		if (x > 1)
			c[i].set(loc[x]);
	}
	for (int i=1;i<n;++i)
	{
		int u,v;
		cin >> u >> v;
		g[u].emplace_back(v);
		g[v].emplace_back(u);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	while (q--)
	{
		int u,v;
		cin >> u >> v;
		cout << get_num(u,v).count() << '\n';
	}
	return 0;
}

void dfs1(int x,int fa)
{
	dep[x] = dep[fa]+1;
	siz[x] = 1;
	f[x] = fa;
	for (const auto y:g[x])
	{
		if (y == fa)
			continue;
		dfs1(y,x);
		siz[x] += siz[y];
		if (!son[x] || siz[son[x]]<siz[y])
			son[x] = y;
	}
}

void dfs2(int x,int tp)
{
	top[x] = tp;
	id[x] = ++num;
	b[num] = c[x];
	if (!son[x])
		return;
	dfs2(son[x],tp);
	for (const auto y:g[x])
	{
		if (y==f[x] || y==son[x])
			continue;
		dfs2(y,y);
	}
}

void build(int p,int l,int r)
{
	if (l == r)
	{
		t[p] = b[l];
		return;
	}
	int mid=l+r>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	t[p] = t[ls]|t[rs];
}

bitset<10010> query(int x,int y,int p,int l,int r)
{
	if (x<=l && y>=r)
		return t[p];
	int mid=l+r>>1;
	bitset<10010> bt;
	if (x <= mid)
		bt |= query(x,y,ls,l,mid);
	if (y > mid)
		bt |= query(x,y,rs,mid+1,r);
	return bt;
}

bitset<10010> get_num(int x,int y)
{
	bitset<10010> bt;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]])
			swap(x,y);
		bt |= query(id[top[x]],id[x],1,1,n);
		x = f[top[x]];
	}
	if (dep[x] > dep[y])
		swap(x,y);
	bt |= query(id[x],id[y],1,1,n);
	return bt;
}

void isPrime()
{
	for (int i=2;i<100000;++i)
	{
		if (!vis[i])
		{
			prime[++e] = i;
			loc[i] = e;
		}
		for (int j=1;j<=e;++j)
		{
			if (i*prime[j] >= 100000)
				break;
			vis[i*prime[j]] = 1;
			if (i%prime[j] == 0)
				break;
		}
	}
}
```

ps ：比赛时担心 bitset 会爆内存，于是采用整型变量按位或维护节点的值，结果样例对了，而比赛结束后惊喜（吓）地发现爆 0 了 qaq
