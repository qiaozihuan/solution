圆方树板子。本题解给出其构造思路。

---

看到题目，立刻可以想到缩点和缩点双联通分量，感性上来说两个东西应该都是树，我们在树上跑 lca 即可。现在考虑精细实现。

对于每一个点双连通分量，建出一个点来表示。

有结论：两个点双至多共用一点，因为共用两点即可合并。于是我们恰好可以用这一点来表示联通性。于是新点应该连向点双内所有的点。一个点能到达另一个点，当且仅当它能通过割点在各个点双间跳跃到另一点。这样所有割点与点双就十分清晰了。

显然这个无向图无环，不然会合并成点双。

可以用 lca 解决问题“$c$ 是否在 $a$ 到 $b$ 的路径上”。于是我们解决了询问 2。至于询问 1，我们可以在确认所询问的边是割边的情况下，直接对代表包含这条边的点双的点进行询问 2，因为路径必然经过。

代码细节很多。要注意询问 1 必须确认边是割边。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+7,S=21,C=1e5+7;
int n,m,q,head[N],to[N*2],last[N*2],u,v,idx,sz[N],p[N];
int lg[N],opt,l,r,k;
int f[N][S],dfn[N],low[N],tot,pos,dep[N],rt;
vector<int> h[N];
bool vis[N],op[N],cnt[N];
stack<int> s;
map<pair<int,int>,int > mp;
inline void add(int u,int v){
	++idx;
	to[idx]=v,last[idx]=head[u],head[u]=idx;
}
inline void add_(int u,int v){
	h[u].push_back(v),h[v].push_back(u);
}
inline void tarjan(int u,int fa){
	dfn[u]=low[u]=++tot,vis[u]=1,s.push(u);
	for(int i=head[u];i;i=last[i]){
		if(!dfn[to[i]]){
			tarjan(to[i],u),low[u]=min(low[u],low[to[i]]);
			if(low[to[i]]>=dfn[u]){
				++pos,add_(pos,u),op[u]=1;
				if(low[to[i]]>dfn[u]){
					mp[{min(to[i],u),max(to[i],u)}]=pos;
				}
				v=0;
				while(v!=to[i]){
					v=s.top(),s.pop(),add_(pos,v);
				}
			}
		}
		else if(to[i]!=fa){
			low[u]=min(low[u],dfn[to[i]]);
		}
	}
}
inline void dfs(int u,int fa){
	dep[u]=dep[fa]+1,f[u][0]=fa;
	for(int i=1;i<=lg[dep[u]];i++){
		f[u][i]=f[f[u][i-1]][i-1];
	}
	for(int i=0;i<h[u].size();i++){
		if(h[u][i]!=fa) dfs(h[u][i],u);
	}
}
inline int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	while(dep[u]>dep[v]) u=f[u][lg[dep[u]-dep[v]]];
	if(u==v) return u;
	for(int i=lg[dep[u]];i>=0;i--){
		if(f[u][i]!=f[v][i]) u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
inline bool solve(int u,int v,int k){
	int pos=lca(u,v);
	return (lca(u,k)==k||lca(v,k)==k)&&dep[k]>=dep[pos];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	for(int i=2;i<N;i++) lg[i]=lg[i>>1]+1;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>u>>v,add(u,v),add(v,u);
	}
	pos=n,rt=1,tarjan(1,0);
	dfs(1,0);
	cin>>q;
	while(q--){
		cin>>opt;
		if(opt==1){
			cin>>u>>v>>l>>r;
			if(l>r) swap(l,r);
			int pos=mp[{l,r}];
			if(!mp.count({l,r})) cout<<"yes\n";
			else cout<<(solve(u,v,l)&&solve(u,v,r)?"no\n":"yes\n");
		}
		else{
			cin>>u>>v>>k;
			cout<<(solve(u,v,k)?"no\n":"yes\n");
		}
	}
	return 0;
}

```
