思考一条 $u$ 到关键点 $v$ 的路径，必然是 $u-\operatorname{lca}-v$。考虑枚举 $\operatorname{lca(u,v)}$，那么 $u-\operatorname{lca}$ 这条路径固定了，然后从该公共祖先点往下查询子树关键点深度最小值即可。

可是我们不能暴力枚举 $u$ 的所有祖先，于是可以用重链剖分，每次从 $u$ 往上跳重链进行查询。整合一下思路，我们要开两颗线段树，两个的下标都是 dfs 序。第一颗 $t_1$ 维护每个点深度和区间最小值，这样子我们可以快速得到子树最浅关键点的深度。第二颗线段树 $t_2$ 维护的是每个点**轻子树**的关键点最浅深度减去两倍该点的深度，原因是 $dis=dep_u+dep_v-2\times dep_{\operatorname{lca(u,v)}}$，在 $dep_u$ 固定的情况下我们只需要维护后两项即可。这样子我们每次对于一条重链可以快速得到该重链的答案。因为有修改边权操作，所以直接对于每个点的深度直接开一个维护修改量差分的树状数组即可。

注意上述轻子树的要求，一开始我搞麻烦了。我当时觉得可以直接忽略这个要求，直接维护整个子树不是形式统一更简单吗（毕竟从重子树来的肯定不优，所以算上去也不会影响答案）？但其实这会很麻烦，遇到后续的修改操作，我们跳重链修改的时候，会是一个区间更新，而且对于维护的 $dep_v-2\times dep_{\operatorname{lca(u,v)}}$ 在遇到增加关键点是前半部分有改动，遇到加减边权，前后部分会发生不同程序的变化或者整体一起变，超级麻烦。但是维护轻子树的时候，每次只会在一条重链的一个位置（从下面上来遇到的第一个位置）进行修改，这是一个单点修改很好维护。

同时上述约束下情况维护的是轻子树的答案千万不能带上重儿子，我一开始为了方便，在用子树信息更新 $t_2$ 的时候没有去掉重儿子，导致了答案错误，你可能会想重儿子上来的信息不会让答案更优那为什么会让答案错误呢？因为在修改的时候，我们并不会从重儿子那里上来更新该点的修改，所以这个信息无法被后续修改更新，在后面可能变成错误信息。

现在需要维护一下修改操作，对于加减某个关键点 $s$，直接在深度的线段树上添加/删除该点的信息，然后跳重链用 $dep_s$ 去更新祖先答案即可。

对于修改边权的话，先在树状数组上更新每个点的深度。对下就是子树每个点的深度改变了，因此就是在 $t_1$ 和 $t_2$ 上进行子树加减。对上的影响是会影响到 $t_2$ 上的重链答案，跳重链更新即可。

时间复杂度 $O(n\log^2n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=1e5+10;
const ll inf=0x3f3f3f3f3f3f3f3f;
void cmax(ll &x,ll y){ x=x>y?x:y; }
void cmin(ll &x,ll y){ x=x<y?x:y; }
int n,q; vector<pair<int,int> > G[maxn];
int Is[maxn],upv[maxn],num=0; ll dep[maxn];
struct BIT{
	ll c[maxn];
	void init(){ memset(c,0,sizeof(c)); }
	int lowbit(int x){ return x&-x; }
	void add(int x,ll v){ for(;x<=n;x+=lowbit(x)) c[x]+=v; }
	ll query(int x){ ll res=0; for(;x;x-=lowbit(x)) res+=c[x]; return res; }
}bit;
struct SegmentTree{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mid ((l+r)>>1)
	ll tag[maxn<<2],mn[maxn<<2];
	void pushup(int p){ mn[p]=min(mn[ls],mn[rs]); }
	void init(){ memset(tag,0,sizeof(tag)); memset(mn,inf,sizeof(mn)); }
	void pushdown(int p){
		mn[ls]+=tag[p]; mn[rs]+=tag[p]; 
		tag[ls]+=tag[p]; tag[rs]+=tag[p]; tag[p]=0; 
	}
	void modify(int p,int l,int r,int ql,int qr,ll v){
		if(ql<=l&&r<=qr){ mn[p]+=v; tag[p]+=v; return ; }
		pushdown(p);
		if(ql<=mid) modify(ls,l,mid,ql,qr,v);
		if(qr>mid) modify(rs,mid+1,r,ql,qr,v);
		pushup(p);
	}
	void update(int p,int l,int r,int x,ll v){
		if(l==r){ mn[p]=v; return ; }
		pushdown(p);
		if(x<=mid) update(ls,l,mid,x,v);
		else update(rs,mid+1,r,x,v);
		pushup(p);
	}
	ll query(int p,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return mn[p];
		pushdown(p); ll res=inf;
		if(ql<=mid) cmin(res,query(ls,l,mid,ql,qr));
		if(qr>mid) cmin(res,query(rs,mid+1,r,ql,qr)); 	
		return res;
	}
}t1,t2;
struct chain{
	int dfn[maxn],sz[maxn],son[maxn];
	int id[maxn],top[maxn],pa[maxn],tot;
	void dfs(int u,int fa){
		sz[u]=1; pa[u]=fa;
		for(auto z:G[u]){
			int v=z.fi,w=z.se;
			if(v==fa) continue;
			dep[v]=dep[u]+w; upv[v]=w; dfs(v,u);
			sz[u]+=sz[v]; if(sz[son[u]]<sz[v]) son[u]=v;
		}
	}
	void dfs2(int u,int fa,int z){
		top[u]=z; dfn[u]=++tot; id[tot]=u;
		if(son[u]) dfs2(son[u],u,z);
		for(auto z:G[u])
			if(z.fi!=fa&&z.fi!=son[u]) dfs2(z.fi,u,z.fi); 
	}
	ll D(int u){ return dep[u]+bit.query(dfn[u]); }
	ll get(int u,int z){
		if(Is[u]) return -D(u);
		if(z){
			if(sz[son[u]]+1<sz[u]) return t1.query(1,1,n,dfn[u]+sz[son[u]]+1,dfn[u]+sz[u]-1)-2*D(u);
			else return inf;
		}else return t1.query(1,1,n,dfn[u],dfn[u]+sz[u]-1)-2*D(u);
	}
	ll query(int u){
		if(!num) return -1; ll ans=inf; int tmp=u;
		while(u){
			cmin(ans,get(u,0));
			cmin(ans,t2.query(1,1,n,dfn[top[u]],dfn[u]));
			u=pa[top[u]];
		}
		return ans+D(tmp);
	}
	void update(int u){
		while(u){
			t2.update(1,1,n,dfn[u],get(u,1));
			u=pa[top[u]];
		}
	}
}t;
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n>>q; bit.init(); t.tot=0;
	for(int i=1;i<=n-1;i++){
		int u,v,w; cin>>u>>v>>w;
		G[u].pb(v,w); G[v].pb(u,w);
	}
	t.dfs(1,0); t.dfs2(1,0,1);
	t1.init(); t2.init();
	for(int i=1;i<=q;i++){
		int type,u,v,w; cin>>type>>u;
		if(type==2){
			if(Is[u]) num--,t1.update(1,1,n,t.dfn[u],inf);
			else num++,t1.update(1,1,n,t.dfn[u],t.D(u));
			Is[u]^=1; t.update(u);
		}else if(type==3){
			cin>>v>>w; if(t.dfn[u]>t.dfn[v]) swap(u,v);
			t1.modify(1,1,n,t.dfn[v],t.dfn[v]+t.sz[v]-1,w-upv[v]);
			t2.modify(1,1,n,t.dfn[v],t.dfn[v]+t.sz[v]-1,upv[v]-w);
			bit.add(t.dfn[v],w-upv[v]); bit.add(t.dfn[v]+t.sz[v],upv[v]-w); 
			upv[v]=w; t.update(u);
		}else cout<<t.query(u)<<"\n"; 
	}
	return 0;
}
```
