强烈谴责出题人，不算轻儿子之间的贡献能过！

注意到答案可以由两部分拼接而成，一部分是向上，一部分向下，我们分别把它记作 $f,g$：$f_i$ 表示 $i$ 结尾的 LIS，即自底向上的 LIS；$g_i$ 表示 $i$ 开头的 LIS，即自顶向下的 LIS。显然这个步骤可以在线段树上维护，转化为单点修改区间最大值问题。在自底向上转移的时候，线段树合并即可。

注意到直接拎出 $f,g$ 是不好求的，因为只有 $i<j$ 时才有 $f_i+g_j$ 的贡献。

因为线段树合并之后每个点的信息可能会遭到修改，并发生改变，这样它就可能不是原来的线段树了。因此考虑使用 DSU on Tree，先初始化出所有的轻儿子，这时候我们就并不关心其内部的线段树形态，只关心每个点的 $f/g$ 值，因此直接在另一棵线段树上查询区间最值更新即可。

对于轻儿子之间的贡献，我们在算完一个轻儿子之后，就直接合并就行了，这样在它的下一个轻儿子，即能查询到这个轻儿子，也能查询到以前的重儿子。

注意到遍历所有轻儿子的时间复杂度是 $O(n\log n)$ 的，因此总时间复杂度为 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,tot,ans,ff[N],gg[N],a[N],fa[N],siz[N],son[N],lsh[N];
struct node{ int ls,rs,f; }t[N<<6];
vector<int> G[N];
struct SegmentTree{
	int root;
	void update(int p,int l,int r,int pos,int val){
		t[p].f=max(t[p].f,val);	
		if(l==r) return;
		int mid=l+r>>1;
		if(pos<=mid){
			if(!t[p].ls) t[p].ls=++tot;
			update(t[p].ls,l,mid,pos,val);
		} else{
			if(!t[p].rs) t[p].rs=++tot;
			update(t[p].rs,mid+1,r,pos,val);
		}
	}
	int ask(int p,int l,int r,int ql,int qr){
		if(!p||ql>qr) return 0;
		if(ql<=l&&r<=qr) return t[p].f;
		int mid=l+r>>1,res=0;
		if(ql<=mid) res=max(res,ask(t[p].ls,l,mid,ql,qr));
		if(mid<qr) res=max(res,ask(t[p].rs,mid+1,r,ql,qr));
		return res;
	}
	int merge(int p,int _){
		if(!p||!_) return p|_;
		t[p].f=max(t[p].f,t[_].f);
		t[p].ls=merge(t[p].ls,t[_].ls);
		t[p].rs=merge(t[p].rs,t[_].rs);
		return p;
	}
}f[N],g[N];
void dfs(int u){
	siz[u]=1;
	for(auto v:G[u]){
		if(v==fa[u]) continue;
		fa[v]=u;
		dfs(v);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void dfs(int u,int rt){
	ans=max({ans,ff[u]+g[rt].ask(g[rt].root,1,m,a[u]+1,m),gg[u]+f[rt].ask(f[rt].root,1,m,1,a[u]-1)});
	for(auto v:G[u]){
		if(v==fa[u]) continue;
		dfs(v,rt);
	}
}
void DSU(int u){
	ff[u]=gg[u]=1;
	if(son[u]){
		for(auto v:G[u]){
			if(v==fa[u]||v==son[u]) continue;
			DSU(v); 
		}
		DSU(son[u]);
		f[u].root=f[son[u]].root;
		g[u].root=g[son[u]].root;
		ff[u]=f[u].ask(f[u].root,1,m,1,a[u]-1)+1;
		gg[u]=g[u].ask(g[u].root,1,m,a[u]+1,m)+1;
		f[u].update(f[u].root,1,m,a[u],ff[u]);
		g[u].update(g[u].root,1,m,a[u],gg[u]);
		for(auto v:G[u]){
			if(v==fa[u]||v==son[u]) continue;
			dfs(v,u);
			ff[u]=max(ff[u],f[v].ask(f[v].root,1,m,1,a[u]-1)+1);
			gg[u]=max(gg[u],g[v].ask(g[v].root,1,m,a[u]+1,m)+1);
			f[u].root=f[u].merge(f[u].root,f[v].root);
			g[u].root=g[u].merge(g[u].root,g[v].root);
		}
	} else f[u].root=++tot,g[u].root=++tot;
	f[u].update(f[u].root,1,m,a[u],ff[u]);
	g[u].update(g[u].root,1,m,a[u],gg[u]);
	ans=max({ans,ff[u],gg[u]});
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i) cin>>a[i],lsh[i]=a[i];
	sort(lsh+1,lsh+n+1);
	m=unique(lsh+1,lsh+n+1)-lsh-1;
	for(int i=1;i<=n;++i) a[i]=lower_bound(lsh+1,lsh+m+1,a[i])-lsh;
	for(int i=1,u,v;i<n;++i){
		cin>>u>>v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	dfs(1);
	DSU(1);
	cout<<ans<<endl;
	return 0;
}
```
