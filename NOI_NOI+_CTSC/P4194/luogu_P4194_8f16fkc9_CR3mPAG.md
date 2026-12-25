# P4194 矩阵 题解
## 一、思考
对于求可行的最大值不难，很容易想到二分答案。关键在于判断如何判断 $mid$ 的可行性。

  对于当前的 $mid$，可以推出 $\sum B_{i,j}\in[\sum A_{i,j}-mid,\sum A_{i,j}+mid]$，设 $sumh_i$ 表示 $A$ 数组第 $i$ 行的和，则有 $\sum_{j=1}^{m} B_{i,j} \in [-mid+sumh_i,mid+sumh_i]$,每一列同理推导。

此时我们需要一个算法能够在有一个明确取值范围的情况下判断方案的可行性。考虑**上下界网络流**，难点变为如何建模。因为我们已知每一行和每一列的范围，那么就把每一行和每一列抽象为一个点。源点 $S$ 到每一行连一条边权为 $[sumh_i-mid,sumh_i+mid]$ 边，每一行和每一列间连一条边权为 $[L,R]$ 的边，每一列 到汇点 $T$ 连一条边权为 $[suml_i-mid,suml_i+mid]$ 边（行和列顺序自然可以调换）,那么存在可行流时（即满流时）行、列、点的限制都会被满足。

二分的正确性也很显然。因为 $mid$ 越大，容量限制 $suml_i+mid-(suml_i-mid)=2mid$ 也就越大，就更容易找到合法解，符合二分单调性。
## 二、代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=405;
const int M=100005;
const int INF=1e18;
struct node
{
	int to,nxt,val;
}edge[M];
int head[M],tot,n,m,s,t,dep[M],cur[M],ss,tt,d[N];
void add(int x,int y,int z)
{
	edge[++tot].to=y;
	edge[tot].val=z;
	edge[tot].nxt=head[x];
	head[x]=tot;
	edge[++tot].to=x;
	edge[tot].val=0;
	edge[tot].nxt=head[y];
	head[y]=tot;
}
bool bfs()
{
	memset(dep,0,sizeof(dep));
	queue<int> q;
	q.push(ss);
	dep[ss]=1;
	while(!q.empty())
	{
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=edge[i].nxt)
		{
			int y=edge[i].to,val=edge[i].val;
			if(val>0&&dep[y]==0)
			{
				dep[y]=dep[x]+1;
				q.push(y);
			}
		}
	}
	return dep[tt]!=0;
}
int dfs(int x,int limit)
{
	if(x==tt||limit==0)
		return limit;
	int ans=0;
	for(int &i=cur[x];i;i=edge[i].nxt)
	{
		int y=edge[i].to,val=edge[i].val;
		if(dep[y]==dep[x]+1&&val>0)
		{
			int flow=dfs(y,min(limit,val));
			if(flow>0)
			{
				edge[i].val-=flow;
				edge[i^1].val+=flow;
				ans+=flow;
				limit-=flow;
				if(limit==0)
					break;
			}
		}
	}
	if(ans==0)
		dep[x]=0;
	return ans;
}
int dinic()
{
	int ans=0;
	while(bfs())
	{
		memcpy(cur,head,sizeof(head));
		ans+=dfs(ss,INF);
	}
	return ans;
}
int L,R,sumh[N],suml[N];
bool check(int x)
{
	tot=1;
	memset(d,0,sizeof(d));
	memset(head,0,sizeof(head));
	int sum=0;
	s=0,t=n+m+1;
	for(int i=1;i<=n;i++)
	{
		add(s,i,2*x);
		d[s]-=sumh[i]-x;
		d[i]+=sumh[i]-x;
		for(int j=1;j<=m;j++)
		{
			add(i,j+n,R-L);
			d[i]-=L;
			d[j+n]+=L;
		}
	}
	for(int i=1;i<=m;i++)
	{
		add(i+n,t,2*x);
		d[i+n]-=suml[i]-x;
		d[t]+=suml[i]-x;
	}
	add(t,s,INF);
	ss=N-2,tt=N-1;
	for(int i=s;i<=t;i++)
	{
		if(d[i]>0)
			add(ss,i,d[i]),sum+=d[i];
		if(d[i]<0)
			add(i,tt,-d[i]);
	}
	return dinic()==sum;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			int x;
			cin>>x;
			sumh[i]+=x;
			suml[j]+=x;
		}
	}
	cin>>L>>R;
	int l=0,r=400000;
	while(l<r)
	{
		int mid=(l+r)>>1;
		if(check(mid))
			r=mid;
		else
			l=mid+1;
	}
	cout<<l;
	return 0;
}
