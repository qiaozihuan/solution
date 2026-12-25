下文中 $m=h,n=w$。

设最长的墙编号为 $p$（若有多个最长的则随便选择一个）。发现除了 $p$ 以外的其他墙若被解锁则都可以使其被 $p$ 包含，则解锁除了 $p$ 以外的其他墙等价于删掉这个墙。

考虑枚举 $p$ 最后所在的位置，那么剩下可能被激光照到的位置是一段前缀和一段后缀。那么我们可以考虑预处理前缀和后缀的答案。

下文中的墙均不考虑 $p$。

设 $f_{i,j,0}$ 为只考虑右端点在 $[1,i]$ 的墙，第 $1$ 到 $i$ 列中有 $j$ 列能被激光照到，且被激光照到的编号最大的位置为 $i$ 的最小花费。不难发现 $f_{i,j,0}=\min\limits_{k=0}^{i-1}f_{k,j-1,0}+w_1(k+1,i-1)+w_2(i)$，其中 $w_1(l+1,r)$ 为右端点在 $[l+1,r]$ 且左端点小于等于 $l$ 的墙的花费总和，$w_2(i)$ 为右端点为 $i$ 的墙的花费总和。边界是 $f_{0,0,0}=0,\forall 1\le i\le n,f_{0,i,0}=\infty$。

直接转移是 $\mathcal O(n^3)$ 的，考虑优化。发现 $\min\limits_{k=0}^{i-1}f_{k,j-1,0}+w_1(k+1,i-1)$ 只需要支持单点修改、区间加和区间查询最小值即可，所以可以对每个 $j$ 开一棵线段树维护。然后计算 $w_2(i)$ 是简单的，这样我们就可以就可以 $\mathcal O(n^2\log n)$ 预处理所有 $f_{i ,j,0}$。

再设一个 $f_{i,j,1}$ 为后缀的花费，转移同理，这样我们就预处理出了前后缀的所有花费。

回到原问题，枚举 $p$ 的左端点为 $i$，那么左边答案为 $j$ 的最小花费为 $\min\limits_{k=0}^{i-1}f_{k,j,0}+w_1(k+1,i+len_p-1)$，发现 $w_1(k+1,i+len_p-1)=w_1(k+1,n)$，因为 $p$ 是最长的墙，所以右端点在 $[i+len_p,n]$ 的墙左端点必然大于 $k$。所以 $\min\limits_{k=0}^{i-1}f_{k,j,0}+w_1(k+1,i+len_p-1)$ 实际上就是预处理 $f_{i,j,0}$ 后第 $j$ 棵线段树上区间 $[0,i-1]$ 的最小值，右边的答案同理。剩下的就很简单了，先对于每个 $j$，求出左边答案为 $j$ 的最小花费，然后对于每个 $j$，求出右边答案为 $j$ 的最小花费，然后二分一下左边的答案即可。

总的时间复杂度为 $\mathcal O(n^2\log n)$。

需要略微卡常。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define mkp make_pair
#define ls (id<<1)
#define rs (id<<1|1)
#define mid (l+r>>1)
using namespace std;
const int N=2010,Inf=1e9+3;
int n,m,w,c[N],L,R,Id,f[N][N][2],fl[N],ans;
vector<pii > vec[N][2];
struct seg{
	int tree[N<<2],tag[N<<2];
	inline void pushdown(int id)
	{
		tree[ls]+=tag[id];
		tag[ls]+=tag[id];
		tree[rs]+=tag[id];
		tag[rs]+=tag[id];
		tag[id]=0;
	}
	inline void update1(int l,int r,int x,int v,int id)
	{
		if(x<l||x>r) return;
		if(l==r)
		{
			tree[id]=v;
			return;
		}
		pushdown(id);
		update1(l,mid,x,v,ls),update1(mid+1,r,x,v,rs);
		tree[id]=min(tree[ls],tree[rs]);
	}
	inline void update2(int l,int r,int x,int y,int v,int id)
	{
		if(x>y||l>y||r<x||tree[id]>w) return;
		if(l>=x&&r<=y)
		{
			tree[id]+=v;
			tag[id]+=v;
			return;
		}
		pushdown(id);
		update2(l,mid,x,y,v,ls),update2(mid+1,r,x,y,v,rs);
		tree[id]=min(tree[ls],tree[rs]);
	}
	inline int query(int l,int r,int x,int y,int id)
	{
		if(x>y||l>y||r<x||tree[id]>w) return Inf;
		if(l>=x&&r<=y) return tree[id];
		pushdown(id);
		return min(query(l,mid,x,y,ls),query(mid+1,r,x,y,rs));
	}
}tr[N][2];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>m>>n>>w;
	for(int i=1;i<=m;i++)
	{
		int l,r;
		cin>>l>>r>>c[i];
		if(r-l>R-L) L=l,R=r,Id=i;
		vec[r][0].push_back(mkp(l,i));
		vec[l][1].push_back(mkp(r,i));
	}
	for(int i=1;i<=n;i++)
	{
		f[0][i][0]=Inf;
		tr[i][0].update1(0,n,0,Inf,1);
	}
	for(int i=1;i<=n;i++)
	{
		int s=0;
		for(pii j:vec[i][0])
		{
			if(j.se!=Id) s+=c[j.se];
		}
		for(int j=1;j<=i;j++)
		{
			f[i][j][0]=tr[j-1][0].query(0,n,0,i-1,1)+s;
		}
		for(int j=1;j<=i;j++)
		{
			tr[j][0].update1(0,n,i,f[i][j][0],1);
			for(pii k:vec[i][0])
			{
				if(k.se==Id) continue;
				tr[j][0].update2(0,n,k.fi,i-1,c[k.se],1);
			}
		}
		for(int j=i+1;j<=n;j++)
		{
			f[i][j][0]=Inf;
			tr[j][0].update1(0,n,i,Inf,1); 
		}
	}
	for(int i=1;i<=n;i++)
	{
		f[n+1][i][1]=Inf;
		tr[i][1].update1(1,n+1,n+1,Inf,1);
	}
	for(int i=n;i;i--)
	{
		int s=0;
		for(pii j:vec[i][1])
		{
			if(j.se!=Id) s+=c[j.se];
		}
		for(int j=1;j<=n-i+1;j++)
		{
			f[i][j][1]=tr[j-1][1].query(1,n+1,i+1,n+1,1)+s;
		}
		for(int j=1;j<=n-i+1;j++)
		{
			tr[j][1].update1(1,n+1,i,f[i][j][1],1);
			for(pii k:vec[i][1])
			{
				if(k.se==Id) continue;
				tr[j][1].update2(1,n+1,i+1,k.fi,c[k.se],1);
			}
		}
		for(int j=n-i+1+1;j<=n;j++)
		{
			f[i][j][1]=Inf;
			tr[j][1].update1(1,n+1,i,Inf,1); 
		}
	}
	for(int i=1;i-L+R<=n;i++)
	{
		int t;
		for(int j=0;j<=n;j++)
		{
			fl[j]=tr[j][0].query(0,n,0,i-1,1);
			if(fl[j]>w) break;
			t=j;
		}
		int nw=w-(i!=L)*c[Id];
		for(int j=max(ans-t+1,0ll);j<=n;j++)
		{
			int fr=tr[j][1].query(1,n+1,i-L+R+1,n+1,1);
			if(fr>nw) break;
			int nans=j+upper_bound(fl,fl+t+1,nw-fr)-fl-1;
			ans=max(ans,nans);
		}
	}
	cout<<ans;
	return 0;
}
```
