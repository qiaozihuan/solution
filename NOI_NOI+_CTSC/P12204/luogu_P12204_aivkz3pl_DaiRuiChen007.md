[Problem Link](https://www.luogu.com.cn/problem/P12204)

把边反向，变成白点的前驱至少有一个黑点。

首先每个 SCC 内部可以直接黑白间隔染色，但我们要使得 SCC 之间没有黑点向黑点的连边。

考虑按拓扑序处理，每次把所有没有入度的 SCC 按上述方法染色，注意到此时每个黑点的所有后继条件已满足且必定染白，则可以删掉这些点。

递归该过程就能得到构造，考虑优化复杂度，注意到删掉只会把原本的 SCC 进一步分裂，因此对于原本的一个 SCC，删掉若干个点后该图依旧是二分图，但此时直接黑白染色可能会让一些没有入度的点被染白。

那么把没有入度的点染黑，然后递归地删除后继，用类似拓扑排序的方法删点直到所有点有入度，然后取一组黑白染色即可。

时间复杂度 $\mathcal O(n+m)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e5+5;
basic_string <int> G[MAXN],V[MAXN],E[MAXN];
int n,m,dfn[MAXN],low[MAXN],dcnt,st[MAXN],tp,bl[MAXN],scnt,deg[MAXN],in[MAXN];
bool ins[MAXN],vis[MAXN],col[MAXN];
void dfs1(int u) {
	dfn[u]=low[u]=++dcnt,st[++tp]=u,ins[u]=true;
	for(int v:G[u]) {
		if(!dfn[v]) dfs1(v),low[u]=min(low[u],low[v]);
		else if(ins[v]) low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]) for(++scnt;ins[u];ins[st[tp--]]=false) bl[st[tp]]=scnt;
}
void dfs2(int u,int x) {
	vis[u]=true;
	for(int v:G[u]) if(bl[v]==x&&!vis[v]) col[v]=col[u]^1,dfs2(v,x);
}
void solve(int x) {
	queue <int> Q;
	for(int u:V[x]) if(!vis[u]&&!in[u]) Q.push(u);
	while(Q.size()) {
		int u=Q.front(); Q.pop(),col[u]=1,vis[u]=1;
		for(int v:G[u]) if(bl[v]==x&&!vis[v]) {
			vis[v]=1;
			for(int e:G[v]) if(bl[e]==x&&!vis[e]&&!--in[e]) Q.push(e);
		}
	}
	for(int u:V[x]) if(!vis[u]) dfs2(u,x);
	for(int u:V[x]) if(col[u]) for(int v:G[u]) if(!vis[v]) {
		vis[v]=1;
		for(int e:G[v]) if(bl[e]==bl[v]) --in[e];
	}
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1,u,v;i<=m;++i) cin>>u>>v,G[v]+=u;
	for(int i=1;i<=n;++i) if(!dfn[i]) dfs1(i);
	for(int i=1;i<=n;++i) {
		V[bl[i]]+=i,dfn[i]=low[i]=0;
		for(int j:G[i]) {
			if(bl[i]^bl[j]) E[bl[i]]+=bl[j],++deg[bl[j]];
			else ++in[j];
		}
	}
	dcnt=0;
	queue <int> Q;
	for(int i=1;i<=scnt;++i) if(!deg[i]) Q.push(i);
	while(Q.size()) {
		int u=Q.front(); Q.pop(),solve(u);
		for(int v:E[u]) if(!--deg[v]) Q.push(v);
	}
	cout<<count(col+1,col+n+1,1)<<"\n";
	for(int i=1;i<=n;++i) if(col[i]) cout<<i<<" ";
	cout<<"\n";
	return 0;
}
```
