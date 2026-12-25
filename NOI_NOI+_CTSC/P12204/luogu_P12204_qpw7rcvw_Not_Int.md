~~我先随便口胡一下无解的情况~~。  
首先考虑无解情况，如果是一个简单的环，简单每个点分配不同颜色即可，所以偶数一定成立。如果是一个简单的链，那么不会生气的人也就是链头一定要在委员会然后依次染色。  
那么考虑都存在的情况，如果图中天然有链头，直接染色然后向后推，推到环上时相当于以某个点开始染一个色，然后以此推，相当于破环成链，然后继续推向下一个环或链。  
那么遇见有多个链连向同一个环，如果 $u$ 是加入，那么 $v$ 直接设成不加入即可，这样条件二已经满足，不需要在考虑环上的点状态，这种情况下环上连续多个不加入不会冲突；如果 $u$ 是不加入，那么不需要考虑 $u$ 是否会与 $v$ 冲突条件一，看做不存在 $u$ 的贡献，完全依赖环。  
所以一定有解。  
~~完全就是输出 -1 根本没有对的~~。  
~~神累了~~。
### 思路
考虑到不会生气的人一定要加入委员会，所以考虑拓扑排序。  
但是图上存在环，考虑 tarjan 缩点。  
然后开始分配颜色。  
考虑一个 scc 内如果有已经染色的点就不用再考虑他，将其他点进行拓扑。每个点 $v$ 如果 $u$ 是委员会的，那么他一定不是委员会的可以直接赋值，如果所有 $u$ 都不是那么 $v$ 为了条件二，一定加入委员会。  
如果还存在单独的环，随便找一点开始染不同色向后推就可以。  
然后考虑不同 scc 间，由于 tarjan 一定先递归完有入度的 scc ，所以编号最大的 scc 就没有入度，然后从大到小遍历。  
剩下的细节看代码吧。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> to[500005];
vector<int> from[500005];
int dfn[500005],low[500005],dfncnt=0;
int stk[500005],top=0;bool bestk[500005];
int scc[500005],sccnum=0;
vector<int> inscc[500005];
void tarjan(int u)
{
	dfn[u]=low[u]=++dfncnt;bestk[u]=1;stk[++top]=u;
	for(int v:to[u])
	{
		if(!dfn[v])
		{
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(bestk[v]) low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u])
	{
		int p;sccnum++;
		do{
			p=stk[top--];
			inscc[sccnum].push_back(p);
			bestk[p]=0;
			scc[p]=sccnum;
		}while(p!=u);
	}
}
int in[500005],col[500005];
void addcol(int u,int cnt)//由于环已经断开，所以要双向搜 
{
	for(int v:to[u])
	{
		if(col[v]!=-1||scc[v]!=cnt) continue;
		col[v]=col[u]^1;addcol(v,cnt); 
	}
	for(int v:from[u])
	{
		if(col[v]!=-1||scc[v]!=cnt) continue;
		col[v]=col[u]^1;addcol(v,cnt); 
	}
}
void dfs(int cnt)
{
	for(int u:inscc[cnt])
	{
		if(col[u]!=-1) continue;
		for(int v:to[u])
		{
			if(col[v]==-1&&scc[v]==cnt) in[v]++;
		}
	}
	queue<int> q;
	for(int u:inscc[cnt])
	{
		if(col[u]!=-1) continue;
		if(!in[u]) col[u]=1,q.push(u);
	}
	while(!q.empty())
	{
		int u=q.front();q.pop();
		for(int v:to[u])
		{
			if(scc[v]!=cnt||col[v]!=-1) continue;
			if(col[u]==1) col[v]=0,q.push(v);
			else if(!(--in[v])) col[v]=1,q.push(v);
		}
	}
	for(int u:inscc[cnt])
	{
		if(col[u]==-1) col[u]=1,addcol(u,cnt);
	}
	for(int u:inscc[cnt])//考虑scc间的贡献，如果某个点在委员会中，由于条件1，可以直接设定v的状态。
	{
        if(col[u]!=1) continue;
        for(int v:to[u])
		{
			if(scc[v]!=cnt) col[v]=0;
		} 
    }
}
int main()
{
	int n,m;cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;cin>>u>>v;//考虑到v使u生气建立反边 
		to[v].push_back(u);
		from[u].push_back(v);
	}
	for(int i=1;i<=n;i++)
	{
		if(!dfn[i]) tarjan(i);
	}
	memset(col,-1,sizeof col);
	for(int i=sccnum;i>0;i--)
	{
		dfs(i);
	}
	int cnt=0;
	for(int i=1;i<=n;i++) if(col[i]==1) cnt++;
	cout<<cnt<<"\n";
	for(int i=1;i<=n;i++)
	{
		if(col[i]==1) cout<<i<<" "; 
	}
}
```
