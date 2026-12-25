观察题面，发现远离根节点需要代价，而接近根节点没有代价，所以我们肯定希望先往根节点走一段，然后再从所在节点的另外一棵子树向外走。

预处理 $g_u$ 代表从 $u$ 的父亲开始，不经过 $u$ 所在子树往外走的最远的距离，则答案为 $\max_{fa_u\in anc(x)}(dep_x-dep_{fa_u}+\min(g_u,t))$。

对于 $g_u\ge t$ 的节点，显然只有深度最小的是有意义的，设其为 $v$。而对于 $g_u<t$ 的节点，只有当它是 $v$ 的祖先时是有意义的。

前面一部分可以用树上倍增找到 $u$，后面直接预处理 $h_u=\max_{v\in anc(u)}(g_v-dep_{fa_v})$ 即可。

时间复杂度 $O(n\log n)$。本题有一些 corner case，可以参考代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
const ll N=200007;
ll T,n,m,ans,dep[N],f[N],p[N][20],g[N][20],h[N];
vector<ll> to[N];
void dfs1(int u,int fa){
	f[u]=dep[u]=dep[fa]+1;
	p[u][0]=fa;
	for (int i=1;i<20;++i) p[u][i]=p[p[u][i-1]][i-1];
	ll tmp=0;
	for (auto v:to[u]) if (v!=fa){
		dfs1(v,u);
		if (f[v]>tmp) tmp=f[v];
		if (tmp>f[u]) swap(f[u],tmp);
	}
	for (auto v:to[u]) if (v!=fa) g[v][0]=(f[u]==f[v]?tmp:f[u])-dep[u];
}
void dfs2(int u,int fa){
	f[u]-=dep[u];
	if (u!=1) h[u]=max(h[fa],g[u][0]-dep[fa]);
	for (int i=1;i<20;++i) g[u][i]=max(g[u][i-1],g[p[u][i-1]][i-1]);
	for (auto v:to[u]) if (v!=fa) dfs2(v,u);
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>T;
	for (int u,v,i=1;i<n;++i){
		cin>>u>>v;
		to[u].emplace_back(v);to[v].emplace_back(u);
	}
	dep[0]=-1;
	dfs1(1,0);dfs2(1,0);
//	for (int i=1;i<=n;++i) cout<<f[i]<<' '<<g[i][0]<<' '<<h[i]<<endl;
	for (int x,d,_=1;_<=m;++_){
		cin>>x>>d;
		if (T){
			x^=ans;d^=ans;
		}
		if (x==1){
			ans=min(f[x],d);
			cout<<ans<<'\n';continue;
		}
		if (d==0){
			ans=dep[x];
			cout<<ans<<'\n';continue;
		}
		if (g[x][19]<d){
			ans=max(min(f[x],d),dep[x]+h[x]);
			cout<<ans<<'\n';continue;
		}
		int u=x;
		ans=min(f[u],d);
		for (int i=19;~i;--i) if (g[p[u][i]][19]>=d) u=p[u][i];
		u=p[u][0];
		ans=max(ans,dep[x]+max(d-dep[u],h[u]));
		cout<<ans<<'\n';
	}
	return 0;
}
```
