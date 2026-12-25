## 思路

1. 先将全部 $m$ 条边加入图中，求出最终的 DAG。维护 `pos[u]` 表示 $u$ 在拓扑序下的下标。
2. 由前 $i$ 条边组成的图是最后 $m$ 条边组成的图的子图。
3. 所以在时刻 $t$ 的时候，拓扑排序排在 $p_i$ 后面的点绝对不可能在以后出现在 $p_i$ 的前面。所以 $p_i$ 在时刻 $t$ 的排名要被确定，需要同时满足两个条件：
   - $p_1, p_2, \cdots, p_{i-1}$ 都能在 $G_t$ 这张图上到达 $p_i$。
   - $p_i$ 都能在 $G_t$ 这张图上到达 $p_{i+1}, p_{i+2}, \cdots, p_n$。
   - $p_1, p_2, \cdots, p_{i-1}$ 都能到达 $p_i$ 的条件是：对于每一个 $j$ 属于 $[1, i-1]$，都至少存在一条有向边 $p_j \to p_r$，满足 $j < r \le i$。
4. 对确定的 $i$ 会其对应的 $j$，设 $f(j, i)$ 表示最早出现一条边 $p_j \to p_r$ 的加边序号。
5. 维护 $A_j = f(j, i)$，观察 $i$ 从 $1$ 递增到 $n$ 时 $A_j$ 的变化。
   - 当扫描到位置 $i$ 时，枚举 $u$ 在最终图中的所有入边 $v \to u$。这条边使得 `pos[v]` 多了一个合法后继 $i$，因此执行单点取最小值更新：`A[pos[v]] = min(A[pos[v]], id)`。更新完的所有入边后，直接查询区间最大值即可。对称的，同理。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=200005,INF=1e9;
struct node
{
	int to,id;
};
int n,m,deg[N],q[N];
int p[N],pos[N],tl[N],tr[N],ans[N],mx[N*4];// p[i]: 拓扑序第 i 个节点；pos[u]: 节点 u 在拓扑序中的位置，tl[i]/tr[i]: 拓扑序第 i 个点前缀/后缀全可达的最早时刻，mx: 线段树维护区间最大值g: 正图；rg: 反图
vector<node> g[N],rg[N];
void pushup(int u)
{
	mx[u]=max(mx[u<<1],mx[u<<1|1]);
	return ;
}
void build(int u,int l,int r)
{
	mx[u]=INF;
	if(l==r)
		return ;
	int mid=(l+r)/2;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	return ;
}
void modify(int u,int l,int r,int idx,int val)
{
	if(l==r)
	{
		if(val<mx[u])
			mx[u]=val;
		return ;
	}
	int mid=(l+r)/2;
	if(idx<=mid)
		modify(u<<1,l,mid,idx,val);
	else
		modify(u<<1|1,mid+1,r,idx,val);
	pushup(u);
	return ;
}
int query(int u,int l,int r,int ql,int qr)
{
	if(ql>qr)
		return 0;
	if(ql<=l&&r<=qr)
		return mx[u];
	int mid=(l+r)/2,res=0;
	if(ql<=mid)
		res=max(res,query(u<<1,l,mid,ql,qr));
	if(qr>mid)
		res=max(res,query(u<<1|1,mid+1,r,ql,qr));
	return res;
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int x,y;
		cin>>x>>y;
		g[x].push_back({y,i});
		rg[y].push_back({x,i});
		deg[y]++;
	}
	int hh=1,tt=0,cnt=0;
	for(int i=1;i<=n;i++)
		if(deg[i]==0)
			q[++tt]=i;
	while(hh<=tt)
	{
		int u=q[hh++];
		p[++cnt]=u;
		pos[u]=cnt;
		for(int i=0;i<g[u].size();i++)
		{
			int v=g[u][i].to;
			deg[v]--;
			if(deg[v]==0)
				q[++tt]=v;
		}
	}
	build(1,1,n);
	for(int i=1;i<=n;i++)
	{
		int u=p[i];
		for(int j=0;j<rg[u].size();j++)
		{
			int v=rg[u][j].to,id=rg[u][j].id;
			modify(1,1,n,pos[v],id);
		}
		tl[i]=query(1,1,n,1,i-1);
	}
	build(1,1,n);
	for(int i=n;i>=1;i--)
	{
		int u=p[i];
		for(int j=0;j<g[u].size();j++)
		{
			int v=g[u][j].to,id=g[u][j].id;
			modify(1,1,n,pos[v],id);
		}
		tr[i]=query(1,1,n,i+1,n);
	}
	for(int i=1;i<=n;i++)
	{
		int res=max(tl[i],tr[i]);
		ans[p[i]]=(res>=INF?-1:res);
	}
	for(int i=1;i<=n;i++)
		cout<<ans[i]<<" ";
	return 0;
}
```
