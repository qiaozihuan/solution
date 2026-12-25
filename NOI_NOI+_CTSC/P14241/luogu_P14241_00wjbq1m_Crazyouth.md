## 分析

考虑暴力做法：每次修改一个红球之后可以立刻找到所有包含它的传感器，直接判断传感器里面是不是和为 $1$。这个做法非常暴力，复杂度高达 $O(n^2m)$。

然后想到一种 trick 叫拆区间，即把每一个传感器覆盖的 $[l,r]$ 拆成若干个线段树上的区间，至多 $O(\log n)$ 个，这样就只需要判断修改的那个红球对应的区间上的传感器的对应区间之和就行了。复杂度降到了 $O(nm\log n)$。

继续考虑线段树维护的优势，发现我们很多时候可以直接排除一些区间，只要它们的区间和 $>1$，因为这样不可能让区间和为 $1$。此时每个线段树区间只有两次扫所有含它的传感器的机会，分别是区间和首次变为 $1$ 以及首次变为 $0$ 的时候，因此扫传感器的总次数均摊是 $O(n+m)$ 的，算上每个传感器覆盖的 $O(\log n)$ 个区间，总复杂度是 $O((n+m)\log n)$ 的。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
basic_string<int> nd[500010],tr[500010<<2],nc;
int val[500010<<2],vis[500010];
int n,m;
long long lastans=0;
inline void check(int p)
{
	if(val[p]>1) return;
	if(val[p]==1)
	{
		for(auto x:tr[p])
		{
			if(vis[x]) continue;
			for(auto t:nd[x])
			{
				if(t==p) continue;
				if(val[t]) goto E;
			}
			lastans+=1ll*x*x;
			vis[x]=1;
			E:;
		}
	}
	else if(!val[p])
	{
		for(auto x:tr[p])
		{
			bool flag=0;
			for(auto t:nd[x])
			{
				if(t==p) continue;
				if(val[t]>1||(val[t]&&flag)) goto F;
				if(val[t]) flag=1;
			}
			if(flag)
			{
				if(!vis[x]) lastans+=1ll*x*x;
				vis[x]=1;
			}
			else
			{
				if(vis[x]) lastans-=1ll*x*x;
				vis[x]=0;
			}
			F:;
		}
	}
}
void build(int s=1,int t=n,int p=1)
{
	if(s==t)
	{
		val[p]=1;
		tr[p].clear();
		tr[p].shrink_to_fit();
		nc.push_back(p);
		return;
	}
	int m=s+t>>1;
	build(s,m,p<<1);build(m+1,t,p<<1|1);
	val[p]=val[p<<1]+val[p<<1|1];
	tr[p].clear();
}
void upd(int l,int r,int x,int s=1,int t=n,int p=1)
{
	if(l<=s&&t<=r)
	{
		nd[x].push_back(p);
		tr[p].push_back(x);
		return;
	}
	int m=s+t>>1;
	if(l<=m) upd(l,r,x,s,m,p<<1);
	if(r>m) upd(l,r,x,m+1,t,p<<1|1);
}
void modify(int k,int s=1,int t=n,int p=1)
{
	if(s==t)
	{
		val[p]=0;
		check(p);
		return;
	}
	int m=s+t>>1;
	if(k<=m) modify(k,s,m,p<<1);
	else modify(k,m+1,t,p<<1|1);
	val[p]=val[p<<1]+val[p<<1|1];
	check(p);
}
void solve()
{
	nc.clear();
	cin>>n>>m;
	build();
	for(int i=1;i<=m;i++)
	{
		int l,r;
		cin>>l>>r;
		l++;r++;
		nd[i].clear();
		nd[i].shrink_to_fit();
		upd(l,r,i);
	}
	for(auto p:nc) check(p);
	cout<<lastans<<' ';
	for(int i=1;i<=n;i++)
	{
		long long a;
		cin>>a;
		(a+=lastans)%=n;
		a++;
		modify(a);
		cout<<lastans<<' ';
	}
	cout<<'\n';
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
}
