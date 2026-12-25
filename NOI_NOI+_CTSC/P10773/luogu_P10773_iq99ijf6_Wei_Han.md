考虑在线段树上每个点维护以 $0$ 开始走完当前区间的权值，合并很简单，记 $val$ 为区间内答案，则 $val = val_l + val_r + t_l\times d_r$ 其中 $t_l$ 和 $d_r$ 分别表示两个区间内 $t$ 和 $d$ 的总和。

之后把边权转点权，然后扔到线段树上直接搞就好了，注意由于是路径询问，两段路径的方向不同，所以线段树上需要维护两个不同方向的答案，链查询时注意合并方向，单点修改不影响，复杂度 $O(n \log^2 n)$。

更多细节可以参照代码，对于链合并部分建议手动模拟一下更方便调试。

```cpp
const ll N=1e6+5,M=2e4+5,mod=1e9+7;
ll n,d[N],t[N],G,dep[N],fa[N],son[N],id[N],w[N],siz[N],top[N],cnt;
vector<pii> g[N];
struct SGT{ll l,r,val1,val2,sumd,sumt;}tree[N<<2];
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline void ad(ll &x,ll y,ll z=0,ll zz=0,ll zzz=0){x=((y+z+zz+zzz)%mod+mod)%mod;}
inline void merge(SGT &a,SGT b,SGT c)
{
	ad(a.sumd,b.sumd,c.sumd),ad(a.sumt,b.sumt,c.sumt);
	ad(a.val1,b.val1,c.val1,b.sumt*c.sumd);
	ad(a.val2,b.val2,c.val2,b.sumd*c.sumt);
}
inline void pushup(ll root){merge(rt,ls,rs);}
inline void build(ll root,ll l,ll r){rt.l=l,rt.r=r;if(l==r) return rt.sumd=d[w[l]],rt.sumt=t[w[l]],void();ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);pushup(root);}
inline void upd(ll root,ll x,ll k){ll l=rt.l,r=rt.r;if(l==r) return rt.sumt=k,void();ll mid=l+r>>1;if(x<=mid) upd(root<<1,x,k);else upd(root<<1|1,x,k);pushup(root);}
inline SGT ask(ll root,ll x,ll y){if(y<x) return {0,0,0,0,0,0};ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt;ll mid=l+r>>1;if(x>mid) return ask(root<<1|1,x,y);if(y<=mid) return ask(root<<1,x,y);SGT c={0,0,0,0,0,0};return merge(c,ask(root<<1,x,y),ask(root<<1|1,x,y)),c;}
inline void dfs1(ll x,ll fat,ll depth){fa[x]=fat,siz[x]=1,dep[x]=depth;for(pii vv:g[x]){ll y=vv.fi,D=vv.se.fi,T=vv.se.se;if(y==fa[x]) continue;dfs1(y,x,depth+1);siz[x]+=siz[y],d[y]=D,t[y]=T;if(siz[y]>siz[son[x]]) son[x]=y;}}
inline void dfs2(ll x,ll nowtop){top[x]=nowtop,id[x]=++cnt,w[cnt]=x;if(!son[x]) return;dfs2(son[x],nowtop);for(pii vv:g[x]) if(vv.fi!=fa[x]&&vv.fi!=son[x]) dfs2(vv.fi,vv.fi);}
inline ll ask_chain(ll x,ll y)
{
	SGT ans1={0,0,0,0,0,0},ans2={0,0,0,0,0,0};ll fl=0;
	while(top[x]^top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y),swap(ans1,ans2),fl^=1;
		merge(ans1,ask(1,id[top[x]],id[x]),ans1);
		x=fa[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y),swap(ans1,ans2),fl^=1;
	merge(ans1,ask(1,id[y]+1,id[x]),ans1);
	if(fl) swap(x,y),swap(ans1,ans2);
	ll ans=0;ad(ans,ans1.val2,ans2.val1,ans1.sumt*ans2.sumd%mod,G*(ans1.sumd+ans2.sumd)%mod);return ans;
}
signed main(){
	read(n);read(G);ll a,b,D,T;fo(1,i,n-1) read(a),read(b),read(D),read(T),g[a].pb({b,{D,T}}),g[b].pb({a,{D,T}});
	dfs1(1,0,1),dfs2(1,1);
	build(1,1,n);
	ll q;read(q);
	fo(1,i,q)
	{
		ll op,x,y,k;
		read(op),read(x),read(y);
		if(!op) read(k),dep[x]<dep[y]?upd(1,id[y],k):upd(1,id[x],k);
		else wr(ask_chain(y,x)),pr;
	}
	return 0;
}
``````
