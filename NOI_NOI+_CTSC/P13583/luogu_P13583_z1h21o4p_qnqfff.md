### 思路

首先注意到重心一定会取，不妨以重心为根。

考虑刻画选的点在一个连通块里的限制，发现就是若一个点被选，则父亲一定选，若一个点不选，则儿子一定不选。

同色只选一个的限制即若选了一个，则另一个不选，若一个不选，则另一个选，直接 2-SAT 即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,a[200010],siz[200010],dfn[400010],low[400010],tim,st[400010],vis[400010],top,bel[400010],scc;vector<int>A[200010],e[200010],g[400010];
void solve(){
	n=read()<<1;for(int i=1;i<=n;i++) A[i].clear(),e[i].clear();for(int i=1;i<=n;i++) a[i]=read(),A[a[i]].push_back(i);for(int i=1;i<n;i++){int u=read(),v=read();e[u].push_back(v);e[v].push_back(u);}
	int rt=0,mi=1e9;function<void(int,int)>dfs=[&](int u,int fa){
		siz[u]=1;int mx=0;for(auto v:e[u]) if(v^fa){dfs(v,u);siz[u]+=siz[v];mx=max(mx,siz[v]);}
		mx=max(mx,n-siz[u]);if(mx<mi) rt=u,mi=mx;
	};dfs(1,0);for(int i=1;i<=2*n;i++) g[i].clear(),dfn[i]=low[i]=vis[i]=0;tim=scc=0;
	for(int i=1;i<=n/2;i++){
		int u=A[i].front(),v=A[i].back();
		g[u].push_back(v+n);g[u+n].push_back(v);g[v].push_back(u+n);g[v+n].push_back(u);
	}
	function<void(int,int)>link=[&](int u,int fa){
		if(fa){g[u].push_back(fa);g[fa+n].push_back(u+n);} 
		for(auto v:e[u]) if(v^fa) link(v,u);
	};link(rt,0);
	function<void(int)>tarjan=[&](int u){
		dfn[u]=low[u]=++tim;st[++top]=u;vis[u]=1;for(auto v:g[u]){
			if(!dfn[v]) tarjan(v),low[u]=min(low[u],low[v]);
			else if(vis[v]) low[u]=min(low[u],dfn[v]);
		}if(dfn[u]==low[u]){scc++;do{vis[st[top]]=0;bel[st[top]]=scc;}while(st[top--]^u);}
	};for(int i=1;i<=2*n;i++) if(!dfn[i]) tarjan(i);
	for(int i=1;i<=n;i++) if(bel[i]==bel[i+n]){cout<<-1<<'\n';return ;}
	vector<int>V;for(int i=1;i<=n;i++) if(bel[i]<bel[i+n]) V.push_back(i);for(auto i:V) cout<<i<<' ';cout<<'\n';
}
signed main(){
	T=read();while(T--) solve();
	return 0;
}
```
