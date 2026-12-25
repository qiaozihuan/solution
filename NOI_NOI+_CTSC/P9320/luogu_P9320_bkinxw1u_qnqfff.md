### 思路

操作 $1$ 是区间推平，考虑 ODT。

考虑如何维护操作 $2$ ，设 $tag_c$ 表示城市 $c$ 加了多少值，询问在给加上就行了。

考虑操作 $1$ 对 $tag$ 又什么影响，容易发现， 设当前这个游客所在城市为 $c$，去的城市为 $C$，那么因为城市变了，因此应该将 $tag_c$ 更新到当前这个游客的答案上，但还有 $tag_C$ 你是不能加的，因此将 $-tag_C$ 给更新到当前游客答案上即可，区间加，单点查，树状数组维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,q,dep[200010],f[200010][21],tag[200010],c[200010];vector<int>e[200010];
void add(int x,int y){for(;x<=m;x+=x&-x) c[x]+=y;}
void add(int l,int r,int v){add(l,v);add(r+1,-v);}
int ask(int x){int ans=0;for(;x;x-=x&-x) ans+=c[x];return ans;}
int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);for(int i=20;~i;i--) if(dep[u]-(1<<i)>=dep[v]) u=f[u][i];if(u==v) return u;
	for(int i=20;~i;i--) if(f[u][i]^f[v][i]) u=f[u][i],v=f[v][i];return f[u][0]; 
}
int dis(int u,int v){return dep[u]+dep[v]-2*dep[lca(u,v)];}
struct ODT{
	struct node{int l,r,v;bool operator<(const node x)const{return l<x.l;}};set<node>t;
	auto split(int pos){
		auto it=t.lower_bound({pos,0,0});if(it!=t.end()&&it->l==pos) return it;it--;
		int l=it->l,r=it->r,v=it->v;t.erase(it);t.insert({l,pos-1,v});return t.insert({pos,r,v}).first;
	}
	void assign(int l,int r,int v){
		auto ed=split(r+1),st=split(l);
		for(auto it=st;it!=ed;it++) add(it->l,it->r,-dis(it->v,v)+tag[it->v]);t.erase(st,ed);t.insert({l,r,v});add(l,r,-tag[v]);
	}
	int query(int pos){
		auto it=t.lower_bound({pos,0,0});
		if(it!=t.end()&&it->l==pos) return ask(pos)+tag[it->v];it--;return ask(pos)+tag[it->v];
	}
}odt;
signed main(){
	n=read();m=read();q=read();for(int i=1;i<=m;i++) odt.t.insert({i,i,read()});for(int i=1;i<n;i++){int u=read(),v=read();e[u].push_back(v);e[v].push_back(u);}
	function<void(int,int)>dfs=[&](int u,int fa){
		dep[u]=dep[fa]+1;f[u][0]=fa;for(int i=1;i<=20;i++) f[u][i]=f[f[u][i-1]][i-1];
		for(auto v:e[u]) if(v^fa) dfs(v,u);	
	};dfs(1,0);while(q--){char opt;cin>>opt;if(opt=='t'){int l=read(),r=read(),v=read();odt.assign(l,r,v);}else if(opt=='e'){int c=read(),v=read();tag[c]+=v;}else{int u=read();cout<<odt.query(u)<<'\n';}}
	return 0;
}
```
