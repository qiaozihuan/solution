首先，我们可以将 SCC 先缩起来。原因是一个连通分量内部的点一定可以互相到达。

于是我们考虑在缩点结束的 DAG 上进行操作。一个点可以被拓扑序小于它的所有点到达，显然当且仅当这个点被加入队列后，有且仅有那个点的入度 $=0$。而由于拓扑排序的序列存的是入度等于 $0$ 的点，因此一个点满足条件当且仅当这个点加入队列后队列中只有一个元素。

考虑使用 kosaraju 求 SCC，我们会发现正图反图上两遍 dfs 完了之后，我们得到的 SCC 顺序恰好就是我们的拓扑序。因此我们只需要对于每一个点，枚举邻居进行转移出入队即可。

复杂度 $O(n+m)$，有一点常数，可以通过。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define N 1000006
using namespace std;
int n,m,dfn[N],vis[N],sccno[N],cnt,scc,in[N],siz[N],qsiz,ok[N];
vector<int> G[N],Gr[N];
struct Edge{int u,v;}E[N<<2];
inline int read()
{
    register int ret=0,bas=1;register char ch=getchar_unlocked();
    while(!isdigit(ch)&&ch!='-')ch=getchar_unlocked();
    while(isdigit(ch))ret=(ret<<3)+(ret<<1)+(ch^48),ch=getchar_unlocked();
    return bas*ret;
}
inline void print(int k)
{
    register int nnum[20],tp=0;
    while(k)nnum[++tp]=k%10,k/=10;
    if(!tp)nnum[++tp]=0;
    for(register int i=tp;i;i--)putchar(nnum[i]^48);
}
void dfs1(int u)
{
	vis[u]=1;
	for(int v:G[u])
		if(!vis[v])dfs1(v);
	dfn[++cnt]=u;
}
void dfs2(int u)
{
	sccno[u]=scc,siz[scc]++;
	for(int v:Gr[u])
		if(!sccno[v])dfs2(v);
}
void getscc()
{
	for(int i=1;i<=n;i++)
		if(!vis[i])dfs1(i);
	for(int i=n;i>=1;i--)
		if(!sccno[dfn[i]])scc++,dfs2(dfn[i]);
}
main()
{
	n=read(),m=read();
	for(int i=1,u,v;i<=m;i++)
	{
		u=read(),v=read();
		G[u].push_back(v),Gr[v].push_back(u);
		E[i]={u,v};
	}
	getscc();
	for(int i=1;i<=n;i++)G[i].clear(),Gr[i].clear();
	for(int i=1;i<=m;i++)
	{
		int su=sccno[E[i].u],sv=sccno[E[i].v];
		if(su==sv)continue;
		G[su].push_back(sv),Gr[sv].push_back(su);
	}
	for(int i=scc;i>=1;i--)
	{
		qsiz++;
		for(int v:G[i])if(v>i)
		{
			if(!in[v])qsiz--;
			in[v]++;
		}
		if(qsiz>1)ok[i]=1;
	}
	qsiz=0;
	for(int i=1;i<=scc;i++)in[i]=0;
	for(int i=1;i<=scc;i++)
	{
		qsiz++;
		for(int v:Gr[i])if(v<i)
		{
			if(!in[v])qsiz--;
			in[v]++;
		}
		if(qsiz>1)ok[i]=1;
	}
	int ans=0;
	for(int i=1;i<=scc;i++)ans+=(ok[i]^1)*siz[i];
	print(ans);
	return 0;
}
```
