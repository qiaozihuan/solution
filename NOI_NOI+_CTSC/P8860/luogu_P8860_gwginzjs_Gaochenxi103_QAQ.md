图论贪心题，本质上是 Prim 算法思想的贪心应用。
## 做法
注意一个点如果被多次查询，除第一次外都不可能删除。因为如果第一次已经删除则这次显然无法再删，若第一次没删除说明在必经路径上这次一样不会删。故只考虑每条边被询问的第一次，记作 $d_i$。特别的认为始终没有被询问的边 $d_i=q+1$。

一个边在当前状态是否可删，取决于它是否是当前从 $1$ 到 $n$ 的必经边。若存在一条路径从 $1$ 到 $n$ 且路径上边都没被询问，那么显然所有的询问的边都是要删除的。如果不存在，说明在查询中有些边需要保留。按照查询顺序考虑删除，越后查询的点越不容易被删。举个例子，边 $A$ 和 $B$ 不能同时被删，但保留任意一个即可满足 $1,n$ 连通。根据题目要求我们会删除较先查询的边。

将 $d_i$ 查询时间设为权值。保留一条从 $1$ 到 $n$ 最小权值最大的路径，称之为**主路径**。在主路径外的查询边一律删除。

考虑反证法，如果保留 $d_i$ 小于主路径最小边的边，删除主路径删一条边。因为它查询靠前，所以主路径径存在且删除的边还未查询，所以它是一条无关紧要的边，依据题目要求会删除。

考虑如何找到主路径。

考虑类似 Prim 最大生成树的贪心建树过程，可以保证任意两点的树上路径包含图上最小瓶颈边。显然通过同样的算法对这个图构建最大生成树，$1$ 到 $n$ 的树上路径的边权最小值就是原图上两点的最小瓶颈边；即从 $1$ 到 $n$ 最大情况下最小要经过的边。所以树上 $1$ 到 $n$ 的路径就是我们要找的主路径。

故从 $1$ 开始每次找到新拓展边中边权最大的即可。

### 实现
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=2e5+10;
int n,m,T,d[N];
int from[N];//拓展到点 i 的边编号
int to[N],st[N];//边 i 的 v 
bool ans[N];
vector<pair<int,int>>G[N]; 
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m>>T;
	for(int i=1;i<=m;i++)
	{
		int u,v;cin>>u>>v;
		to[i]=v;
		st[i]=u;
		G[u].push_back({v,i});
		G[v].push_back({u,i});
	}
	for(int i=1;i<=m;i++)d[i]=T+1;
	for(int i=1;i<=m;i++)ans[i]=1;
	for(int i=1;i<=T;i++)
	{
		int x;cin>>x;
		if(d[x]!=T+1)ans[i]=0;
		else d[x]=i;
	}
	to[m+1]=1;
	priority_queue<pair<int,int>> q;
	q.push({0,m+1});
	while(q.size())
	{
		int eg=q.top().second;q.pop();
		int u=to[eg];
		if(from[u])continue;
		from[u]=eg;
		for(auto v:G[u])
		{
			q.push({d[v.second],v.second});
		}
	}
	int x=n;
	while(x)
	{
		ans[d[from[x]]]=0;
		x=st[from[x]];
	}
	for(int i=1;i<=T;i++)cout<<ans[i]<<"\n";
    return 0;
}
```
::::
