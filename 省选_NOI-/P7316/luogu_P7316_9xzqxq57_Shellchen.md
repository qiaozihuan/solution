注意到 $K$ 很小，于是可以想到这么一个做法：

开 $N$ 棵线段树，每棵 $M$ 个结点，表示麦田的一行。

那么对于每行，直接遍历所有操作，进行区间修改即可。具体地，先进行一次全局加 $1$，之后因为 $(X_i-x)^2$ 是恒定的，所以找到 $(Y_i-y)^2 \le R_i^2-(X_i-x)^2$ 的点，也就是对 $[Y_i-\sqrt{R_i^2-(X_i-x)^2},Y_i+\sqrt{R_i^2-(X_i-x)^2}]$ 区间置 $0$。所有操作之后直接全局求和即可。

这样的话，时间复杂度是 $O(NK\log M)$ 的，可以过。但空间是 $O(NM)$ 的，远超 64MB 的限制。那么如何优化呢？

考虑不把所有 $N$ 棵线段树同时开出来，而是只开一棵，遍历到后面的行的时候清空线段树即可（也就是全局置 $0$）。时间复杂度不变，空间优化至 $O(M)$。做完了。

~~代码懒得放了。~~ 感觉说得有点烂所以还是放一下。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define lowbit(x) ((x)&(-(x)))
const int N=1e5+10,mod=998244353;
struct sgt
{
	struct node
	{
		int sum;
		int add;
		int set;
	}tr[N<<2];
	void pushup(int u)
	{
		tr[u].sum=tr[u*2].sum+tr[u*2+1].sum; 
	}
	void adda(int u,int l,int r,int v)
	{
		tr[u].add+=v;
		tr[u].sum+=(r-l+1)*v;
	}
	void adds(int u)
	{
		tr[u].sum=tr[u].add=0;
		tr[u].set=1;
	}
	void pushdown(int u,int l,int r)
	{
		int mid=l+r>>1;
		if(tr[u].set)
		{
			adds(u*2);
			adds(u*2+1);
			tr[u].set=0;
		}
		if(tr[u].add)
		{
			adda(u*2,l,mid,tr[u].add);
			adda(u*2+1,mid+1,r,tr[u].add);
			tr[u].add=0;
		}
	}
	void set0(int u,int l,int r,int L,int R)
	{
		if(L<=l&&r<=R)
		{
			adds(u);
			return;
		}
		pushdown(u,l,r);
		int mid=l+r>>1;
		if(L<=mid) set0(u*2,l,mid,L,R);
		if(R>mid) set0(u*2+1,mid+1,r,L,R);
		pushup(u);
	}
}tr;
int x[N],y[N],r[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m,k;
	cin>>n>>m>>k;
	for(int i=1;i<=k;i++) cin>>x[i]>>y[i]>>r[i];
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		tr.set0(1,1,m,1,m);
		for(int j=1;j<=k;j++)
		{
			tr.adda(1,1,m,1);
			int dy=x[j]-i;
			dy=dy*dy;
			int dx2=r[j]*r[j]-dy;
			if(dx2<0) continue;
			dx2=sqrt(dx2);
			tr.set0(1,1,m,y[j]-dx2,y[j]+dx2);
		}
		ans+=tr.tr[1].sum;
	}
	cout<<ans;
	return 0;
}
```
:::
