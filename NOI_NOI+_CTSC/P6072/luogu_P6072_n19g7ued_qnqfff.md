### 思路

以 $1$ 为根，将每个点的点权设为到根链边权的异或和，容易发现一定存在一个点使得一条路径在这个点子树内，另一条路劲在子树外，设 $in_i$ 表示 $i$ 子树内选两个点的异或最大和，$out_i$ 表示 $i$ 子树外选两个点的异或最大和，则答案为 $\max\limits_{i\neq1}{in_i+out_i}$。

考虑怎么求 $in$，容易发现是 dsu on tree 板子，每次保留重儿子信息即可。

考虑怎么求 $out$，先找出全局异或最大的两个点 $u,v$，将 $u$ 和 $v$ 到根链标记，则没被标记的点的答案就是全局异或最大和，现在只剩下两条链了，直接暴力遍历这两条链求答案即可。

求异或最大和可以使用 trie。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,typ,n,dis[500010];vector<array<int,2>>e[500010];
struct TRIE{
	int tr[10000010][2],val[10000010],cnt;
	void clear(){for(int i=0;i<=cnt;i++) tr[i][0]=tr[i][1]=val[i]=0;cnt=0;}
	void ins(int x,int id){int u=0;for(int i=31;~i;i--){if(!tr[u][x>>i&1]) tr[u][x>>i&1]=++cnt;u=tr[u][x>>i&1];}val[u]=id;}
	array<int,2>query(int x){int u=0,res=0;for(int i=31;~i;i--){if(tr[u][x>>i&1^1]) res+=1ll<<i,u=tr[u][x>>i&1^1];else u=tr[u][x>>i&1];}return {res,val[u]};}
}trie;
struct IN{
	int f[500010],siz[500010],son[500010],dfn[500010],tim,id[500010],res[500010];
	void solve(){
		function<void(int,int)>dfs=[&](int u,int fa){f[u]=fa;siz[u]=1;son[u]=0;for(auto v:e[u]) if(v[0]^fa){dfs(v[0],u);siz[u]+=siz[v[0]];if(siz[v[0]]>siz[son[u]]) son[u]=v[0];}};dfs(1,0);
		function<void(int,int)>_dfs=[&](int u,int tp){id[dfn[u]=++tim]=u;if(son[u]) _dfs(son[u],tp);for(auto v:e[u]) if(v[0]^f[u]&&v[0]^son[u]) _dfs(v[0],v[0]);};tim=0;_dfs(1,1);
		function<void(int,int)>dsu=[&](int u,int opt){
			res[u]=0;for(auto v:e[u]) if(v[0]^f[u]&&v[0]^son[u]){dsu(v[0],0);res[u]=max(res[u],res[v[0]]);}if(son[u]){dsu(son[u],1);res[u]=max(res[u],res[son[u]]);}trie.ins(dis[u],u);res[u]=max(res[u],trie.query(dis[u])[0]);
			for(auto v:e[u]) if(v[0]^f[u]&&v[0]^son[u]){for(int i=dfn[v[0]];i<=dfn[v[0]]+siz[v[0]]-1;i++){trie.ins(dis[id[i]],id[i]); res[u]=max(res[u],trie.query(dis[id[i]])[0]);}}if(!opt) trie.clear();
		};dsu(1,0);
	}
}in;
struct OUT{
	int res[500010],f[500010],dep[500010],flg[500010];
	void solve(){
		array<int,3>mx={0,0,0};
		function<void(int,int)>dfs=[&](int u,int fa){
			trie.ins(dis[u],u);auto tmp=trie.query(dis[u]);if(tmp[0]>mx[0]) mx={tmp[0],u,tmp[1]};f[u]=fa;dep[u]=dep[fa]+1;
			for(auto v:e[u]) if(v[0]^fa) dfs(v[0],u);
		};dfs(1,0);
		function<void(int,int)>init=[&](int u,int opt){
			if(!(flg[u]&opt)&&u^1){trie.ins(dis[u],u);auto tmp=trie.query(dis[u]);if(tmp[0]>mx[0]) mx={tmp[0],u,tmp[1]};}else return ;
			for(auto v:e[u]) if(v[0]^f[u]) init(v[0],opt);
		};function<void(int,int)>upd=[&](int u,int opt){
			res[u]=mx[0];trie.ins(dis[u],u);auto tmp=trie.query(dis[u]);if(tmp[0]>mx[0]) mx={tmp[0],u,tmp[1]};
			for(auto v:e[u]) if(v[0]^f[u]&&flg[v[0]]^opt) init(v[0],opt);for(auto v:e[u]) if(v[0]^f[u]&&flg[v[0]]==opt) upd(v[0],opt);
		};int old=mx[0];for(int i=1;i<=n;i++) flg[i]=0;int u=mx[1];while(u^1) flg[u]=1,u=f[u];trie.clear();mx={0,0,0};upd(1,1);
		u=mx[2];while(u^1) flg[u]=2,u=f[u];trie.clear();mx={0,0,0};upd(1,2);for(int i=2;i<=n;i++) if(!flg[i]) res[i]=old;
	}
}out;
void solve(){
	n=read();for(int i=1;i<=n;i++) e[i].clear();for(int i=1;i<n;i++){int u=read(),v=read(),w=read();e[u].push_back({v,w});e[v].push_back({u,w});}
	function<void(int,int)>dfs=[&](int u,int fa){for(auto v:e[u]) if(v[0]^fa) dis[v[0]]=dis[u]^v[1],dfs(v[0],u);};dfs(1,0);
	trie.clear();in.solve();trie.clear();out.solve();int ans=0;for(int i=2;i<=n;i++) ans=max(ans,in.res[i]+out.res[i]);cout<<ans<<'\n';
}
signed main(){
    typ=0;T=1;while(T--) solve();
    return 0;
}
```
