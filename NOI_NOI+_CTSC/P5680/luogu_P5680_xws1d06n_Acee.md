~~应该是我语文不好，读了三遍题。~~

读懂题了这题就是板了，先按题意建出最短路树。

然后一眼虚树，发现跟[这个题](https://www.luogu.com.cn/problem/P2495)几乎就没区别了啊，在虚树上面进行简单动态规划就行了啊。

设 $f_u$ 为断掉子树关键点的最小代价。

转移的话就是 $f_u = \sum\limits_{(u, v) \in E} \min(f_v, w)$。

十分的显然。

code：
```cpp
#include <bits/stdc++.h>

using namespace std;

#define ll long long
#define REP(i, l, r) for(int i = l; i <= r; ++i)
#define PER(i, r, l) for(int i = r; i >= l; --i)

namespace Main {
	const int N = 100000 + 5;
	int n, m, rt, Q;
	struct edge {int v, w;};
	vector<edge> e[N];
	int pre[N];
	int dis[N]; bool vis[N];
	void dijkstra() {
		memset(dis,0x3f,sizeof(dis)),memset(vis,0,sizeof(vis));
		priority_queue<pair<int,int> > q;
		q.push({0, rt}); dis[rt]=0;
		while(!q.empty()) {
			int u=q.top().second; q.pop(); 
			if(vis[u])continue; vis[u]=1;
			for(auto &t: e[u]) {
				if(dis[t.v]>dis[u]+t.w) {
					dis[t.v]=dis[u]+t.w;
					pre[t.v]=u;
					q.push({-dis[t.v], t.v});
				}
				else if(dis[t.v]==dis[u]+t.w) pre[t.v]=min(pre[t.v],u);
			}
		}
	}
	
	
	vector<int> clr;
	int dfn[N];
	vector<edge> tr[N];
	bool bj[N];
	int fa[N][20],dep[N],dfnnum;
	bool cmp(int x,int y) { return dfn[x]<dfn[y];}
	void dfs(int u,int prt) {
		dfn[u]=++dfnnum;
		fa[u][0]=prt; dep[u]=dep[prt]+1;
		for(int i=1;i<=19;++i) fa[u][i]=fa[fa[u][i-1]][i-1];
		for(auto&t: tr[u]) {
			if(t.v==prt)continue; 
			dfs(t.v,u);
		}
	}
	int lca(int u,int v){
		if(dep[u]<dep[v])swap(u,v);
		int l=dep[u]-dep[v];
		for(int i=19;~i;--i) if(l>>i&1) u=fa[u][i];
		if(u==v)return u;
		for(int i=19;~i;--i)if(fa[u][i]^fa[v][i])u=fa[u][i],v=fa[v][i];
		return fa[u][0];
	}
	int ask(int u,int v){return dis[u]+dis[v]-2*dis[lca(u,v)];}
	
	int tmp[N],a[N];
	
	vector<edge> g[N];
	int dp[N];
	void TreeDP(int u,int prt) {
		dp[u]=1e9;
		int res=0;
		for(auto &t: g[u]) {
			int v=t.v,w=t.w;
			if(v==prt)continue;
			TreeDP(v,u);
			if(bj[v])res+=w;
			else res+=min(dp[v],w);
		}
		dp[u]=res;
	} 
	int main() {
		ios::sync_with_stdio(false);
		cin.tie(0), cout.tie(0);
		cin>>n>>m>>rt>>Q;
		REP(i,1,m){
			int u,v,w;
			cin>>u>>v>>w;
			e[u].push_back({v,w}),e[v].push_back({u, w});
		}
		dijkstra();
		for(int i=1;i<=n;++i) {
			tr[pre[i]].push_back({i,dis[i]-dis[pre[i]]});
		}
		dfs(rt,0);
		while(Q--) {
			int op, k;
			cin>>op>>k;
			if(op==0) {
				REP(i,1,k) {
					int x;
					cin>>x; bj[x]^=1;
				}
			}
			else {
				clr.clear();
				REP(i,1,k)cin>>tmp[i];
				tmp[++k]=rt;
				sort(tmp+1,tmp+1+k,cmp);
				
				int tot = 0;
				for(int i = 1; i < k; ++i) a[++tot] = tmp[i], a[++tot] = lca(tmp[i], tmp[i + 1]);
				a[++tot] = tmp[k];
				sort(a + 1, a + 1 + tot, cmp);
				tot = unique(a + 1, a + 1 + tot) - a - 1;
				for(int i = 1; i <= tot; ++i) clr.emplace_back(a[i]);
				for(int i = 1; i < tot; ++i) {
					int l = lca(a[i], a[i + 1]);
//					cout<<l<<' '<<a[i+1]<<'\n';
					g[l].push_back({a[i + 1], ask(l, a[i + 1])});
					clr.emplace_back(l);
				}
				TreeDP(rt,0);
				if(dp[rt]==0)cout<<-1<<'\n';
				else cout<<dp[rt]<<'\n'; 
				for(int &u:clr) {
					g[u].clear();
					dp[u]=1e9;
				}
			}
		}
		return 0;
	}
}

int main() {
#ifdef LOCAL
	freopen("task.in", "r", stdin);
	freopen("task.out", "w", stdout);
	freopen("task.err", "w", stderr);
#endif
	Main :: main();
	return 0;
}
```
