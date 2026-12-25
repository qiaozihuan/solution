码力题。

如果按照题目当中的定义处理一个点的贡献的话，感觉比较困难。所以将一个点的贡献转化为 $val_{x,y}$，表示当根为 $y$ 时，点 $x$ 的子树里有多少点是比点 $x$ 早访问的。设 $ans_x$ 表示以点 $x$ 为根时危险度的大小，则 $ans_x=\sum_{i=1}^{n}val_{i,x}$。

$ans_x$ 是可以用换根 DP 求出来的。DP 的过程中，子树的查询可以通过利用 dfn 序转化为区间查询，可参考 [P10814](https://www.luogu.com.cn/problem/P10814)。

而对于交换操作，假设要交换的两个地点分别为 $x,y$，其中在交换之前 $x$ 比 $y$ 早访问，而点 $z$ 为 $x$ 到 $y$ 的简单路径上的一个点（可以为 $x$ 或 $y$）。那么我们实际上要做的就是对以 $z$ 为根的情况下，$x$ 的子树里的每一个点的 $ans_{x^{'}}$ 加 $1$，$y$ 的子树里的每一个点的 $ans_{y^{'}}$ 减 $1$，其中 $x^{'}$ 和 $y^{'}$ 分别为 $x$ 和 $y$ 子树内的点。这主要是因为这两个点的访问时间是相邻的，因此若以不在这两个点的子树内的点为根，这两个点的交换是不会影响最后的答案的。

这就要求我们动态维护最小值，可以用线段树。

3.44KB 的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=2e5+10;
int n,m,num[N],rak[N],val[N][2],str[N];
int ls,head[N];
int Time,dfn[N],rhk[N],siz[N],sum[N],dp[N];
struct edge{
	int to,net;
}s[N<<1];
struct Q{
	int x,y,z,F;
};
struct tree{
	int sum,mini,plus;
}tr[N<<2];
vector<Q>q[N];
void add(int x,int y) {s[++ls]=(edge){y,head[x]},head[x]=ls;}
int lowbit(int x) {return x&(-x);}
void update(int x) {for(;x<=n;x+=lowbit(x)) str[x]++;}
int SUM(int x) {int sum=0;for(;x;x-=lowbit(x)) sum+=str[x];return sum;}
void dfs1(int x,int y)
{
	siz[x]=1,dfn[x]=++Time,rhk[Time]=x;
	for(int i=head[x];i;i=s[i].net)
	{
		int u=s[i].to;
		if(u==y) continue;
		dfs1(u,x);
		siz[x]+=siz[u];
	}
	q[dfn[x]-1].push_back((Q){rak[x],x,0,-1}),q[dfn[x]+siz[x]-1].push_back((Q){rak[x],x,0,1});
	q[dfn[x]-1].push_back((Q){rak[y],x,1,-1}),q[dfn[x]+siz[x]-1].push_back((Q){rak[y],x,1,1});
}
void dfs2(int x,int y)
{
	sum[x]=val[x][0]; 
	for(int i=head[x];i;i=s[i].net)
	{
		int u=s[i].to;
		if(u==y) continue;
		dfs2(u,x);
		sum[x]+=sum[u];
	}
}
void pushdown(int k,int l,int r)
{
	if(!tr[k].plus) return;
	int mid=(l+r+1)>>1,k1=k<<1,k2=k<<1|1,pl=tr[k].plus;
	tr[k1].sum+=(mid-l+1)*pl,tr[k1].plus+=pl,tr[k1].mini+=pl;
	tr[k2].sum+=(r-mid)*pl,tr[k2].plus+=pl,tr[k2].mini+=pl;
	tr[k].plus=0;
}
void change1(int k,int l,int r,int x,int v)
{
	if(l==r)
	{
		tr[k].sum=tr[k].mini=v;
		return;
	}
	int mid=(l+r)>>1,k1=k<<1,k2=k<<1|1;
	pushdown(k,l,r);
	if(x<=mid) change1(k1,l,mid,x,v);
	else change1(k2,mid+1,r,x,v);
	tr[k].sum=tr[k1].sum+tr[k2].sum;
	tr[k].mini=min(tr[k1].mini,tr[k2].mini);
}
void dfs3(int x,int y,int v)
{
	dp[x]=sum[x]+v;
	change1(1,1,n,dfn[x],dp[x]);
	for(int i=head[x];i;i=s[i].net)
	{
		int u=s[i].to;
		if(u==y) continue;
		dfs3(u,x,dp[x]-sum[u]-val[u][1]+rak[u]-val[u][0]-1); 
	}
}
void change2(int k,int l,int r,int x,int y,int v)
{
	if(x>y) return;
	if(x<=l&&r<=y)
	{
		tr[k].sum+=(r-l+1)*v,tr[k].plus+=v,tr[k].mini+=v;
		return;
	}
	int mid=(l+r)>>1,k1=k<<1,k2=k<<1|1;
	pushdown(k,l,r);
	if(x<=mid) change2(k1,l,mid,x,y,v);
	if(y>mid) change2(k2,mid+1,r,x,y,v);
	tr[k].sum=tr[k1].sum+tr[k2].sum;
	tr[k].mini=min(tr[k1].mini,tr[k2].mini);
}
int query(int k,int l,int r,int x)
{
	if(l==r) return tr[k].sum;
	int mid=(l+r)>>1,k1=k<<1,k2=k<<1|1;
	pushdown(k,l,r);
	if(x<=mid) return query(k1,l,mid,x);
	else return query(k2,mid+1,r,x);
}
int get(int x,int y)
{
	for(int i=head[x];i;i=s[i].net)
	{
		int u=s[i].to;
		if(dfn[u]<dfn[x]) continue;
		if(dfn[u]<=dfn[y]&&dfn[y]<=dfn[u]+siz[u]-1) return u;
	}
}
signed main()
{
	scanf("%lld%lld",&n,&m),rak[0]=1;
	for(int i=1;i<=n;i++) scanf("%lld",&num[i]),rak[num[i]]=i;
	for(int i=1;i<n;i++)
	{
		int x,y;
		scanf("%lld%lld",&x,&y);
		add(x,y),add(y,x);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++)
	{
		update(rak[rhk[i]]);
		for(Q j:q[i]) val[j.y][j.z]+=SUM(j.x-1)*j.F;
	}
	dfs2(1,0),dfs3(1,0,0);
	printf("%lld\n",tr[1].mini);
	for(int i=1;i<=m;i++)
	{
		int x,u,v;
		scanf("%lld",&x);
		u=num[x],v=num[x+1];
		swap(num[x],num[x+1]); 
		if(dfn[v]<=dfn[u]&&dfn[u]<=dfn[v]+siz[v]-1)
		{
			int w=get(v,u);
			change2(1,1,n,dfn[u],dfn[u]+siz[u]-1,1);
			change2(1,1,n,1,dfn[w]-1,-1);
			change2(1,1,n,dfn[w]+siz[w],n,-1);
		}
		else if(dfn[u]<=dfn[v]&&dfn[v]<=dfn[u]+siz[u]-1)
		{
			int w=get(u,v);
			change2(1,1,n,dfn[v],dfn[v]+siz[v]-1,-1);
			change2(1,1,n,1,dfn[w]-1,1);
			change2(1,1,n,dfn[w]+siz[w],n,1);
		}
		else
		{
			change2(1,1,n,dfn[u],dfn[u]+siz[u]-1,1);
			change2(1,1,n,dfn[v],dfn[v]+siz[v]-1,-1);
		}
		printf("%lld\n",tr[1].mini);
	}
	return 0;
}
```
