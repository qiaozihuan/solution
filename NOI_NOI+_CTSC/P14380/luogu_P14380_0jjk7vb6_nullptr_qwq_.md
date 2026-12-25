令 $P(u,v)$ 表示 $u\to v$ 路径上的点集，那么有 $f(l,r)=P(l,l+1)\cup P(l+1,l+2)\cup\cdots\cup P(r-1,r)$。注意到 $f(l+1,r)\subseteq f(l,r),f(l,r-1)\subseteq f(l,r)$，因此一个 $f(l,r)$ 有效当且仅当前面两个都是它的**真子集**。而 $f(l+1,r)=f(l,r)$ 等价于 $P(l,l+1)\subseteq f(l+1,r)$。直接扫描线 $l$，对树链做值覆盖，求一下 $P(l,l+1)$ 上的最大值，就是使得这个条件成立的最小 $r$。对于 $r$ 同理可以找到这样的 $l$。这里有 $n$ 次树链赋值，$n$ 次查树链 $\min,\max$。可以使用全局平衡二叉树降低复杂度。

有这两个信息之后，就会在平面上 ban 掉一些 $1\times t$ 或者 $t\times 1$ 的矩形，现在要查询 $[l,r]\times[l,r]$ 内部没被覆盖的点数。直接扫描线 $r$，维护历史和线段树即可，信息是最小值以及最小值个数（最小值自然是 $0$）。当然这里矩形形态特殊，所以可能好维护一点。时间复杂度 $\mathcal O(n\log n)$。

赛时代码使用了树剖线段树，复杂度 $\mathcal O(n\log^2n)$。

``` cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define uint unsigned
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define eb emplace_back
#define SZ(x) ((int)x.size())
#define all(x) x.begin(),x.end()
using namespace std;
bool ST;
void fre(){
	// freopen("unearthed.in","r",stdin),freopen("unearthed.out","w",stdout);
}
char buf[1<<20],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
namespace Fastio{}using namespace Fastio;
#define cin Fastio::cin
#define cout Fastio::cout
#define endl Fastio::endl
inline int lowbit(int x){ return x&(-x); }
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int mod=998244353,maxn=500005;
ll ans[maxn];
vector<pii>qu[maxn];
int n,zsy;
namespace seg{
	#define ls (o<<1)
	#define rs (o<<1|1)
	ll t[maxn<<2];
	int mn[maxn<<2],cnt[maxn<<2],tag[maxn<<2];
	inline void up(int o){
		t[o]=t[ls]+t[rs],mn[o]=min(mn[ls],mn[rs]),cnt[o]=cnt[ls]*(mn[o]==mn[ls])+cnt[rs]*(mn[o]==mn[rs]);
	}
	inline void mt(int o,int val){ tag[o]+=val,t[o]+=1ll*cnt[o]*val; }
	inline void pd(int o){
		if(tag[o]){
			if(mn[ls]==mn[o])mt(ls,tag[o]);
			if(mn[rs]==mn[o])mt(rs,tag[o]);
			tag[o]=0;
		}
	}
	inline void build(int o,int l,int r){
		cnt[o]=r-l+1;
		if(l==r)return;
		int mid=(l+r)>>1;build(ls,l,mid),build(rs,mid+1,r);
	}
	inline void update1(int o,int l,int r,int pos){
		if(l==r)return mn[o]=1,void();
		int mid=(l+r)>>1;pd(o);
		(pos<=mid)?update1(ls,l,mid,pos):update1(rs,mid+1,r,pos);
		up(o);
	}
	inline void update2(int o,int l,int r,int ql,int qr,int val){
		if(ql>qr||mn[o]>0)return;
		if(ql<=l&&qr>=r)return mt(o,val),void();
		int mid=(l+r)>>1;pd(o);
		if(ql<=mid)update2(ls,l,mid,ql,qr,val);
		if(qr>mid)update2(rs,mid+1,r,ql,qr,val);
		up(o);
	}
	inline ll query(int o,int l,int r,int ql,int qr){
		if(ql<=l&&qr>=r)return t[o];
		int mid=(l+r)>>1;pd(o);ll res=0;
		if(ql<=mid)res=query(ls,l,mid,ql,qr);
		if(qr>mid)res+=query(rs,mid+1,r,ql,qr);
		return res;
	}
	#undef ls
	#undef rs
}
vector<int>g[maxn];
int son[maxn],siz[maxn],fa[maxn],dep[maxn],dfn[maxn],top[maxn],tim,rev[maxn];
inline void dfs(int u){
	F(i,0,SZ(g[u])-1)if(g[u][i]==fa[u]){ g[u].erase(g[u].begin()+i);break; }
	siz[u]=1,son[u]=0,dep[u]=dep[fa[u]]+1;
	for(int v:g[u]){
		fa[v]=u,dfs(v),siz[u]+=siz[v];
		if(siz[v]>siz[son[u]])son[u]=v;
	}
}
inline void dfs1(int u,int t){
	top[u]=t,rev[dfn[u]=++tim]=u;
	if(!son[u])return;
	dfs1(son[u],t);
	for(int v:g[u])if(v^son[u])dfs1(v,v);
}
function<int(int,int)>G;
namespace s2{
	#define ls (o<<1)
	#define rs (o<<1|1)
	int t[maxn<<2],tag[maxn<<2];
	inline void mt(int o,int val){ tag[o]=t[o]=val; }
	inline void pd(int o){ if(tag[o])mt(ls,tag[o]),mt(rs,tag[o]),tag[o]=0; }
	inline void update(int o,int l,int r,int ql,int qr,int val){
		if(ql<=l&&qr>=r)return mt(o,val),void();
		int mid=(l+r)>>1;pd(o);
		if(ql<=mid)update(ls,l,mid,ql,qr,val);
		if(qr>mid)update(rs,mid+1,r,ql,qr,val);
		t[o]=G(t[ls],t[rs]);
	}
	inline int qry(int o,int l,int r,int ql,int qr){
		if(ql<=l&&qr>=r)return t[o];
		int mid=(l+r)>>1;pd(o);
		if(qr<=mid)return qry(ls,l,mid,ql,qr);
		if(ql>mid)return qry(rs,mid+1,r,ql,qr);
		return G(qry(ls,l,mid,ql,qr),qry(rs,mid+1,r,ql,qr));
	}
	#undef ls
	#undef rs
}
inline void linkupd(int u,int v,int val){
	for(;top[u]^top[v];u=fa[top[u]]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		s2::update(1,1,n,dfn[top[u]],dfn[u],val);
	}
	if(dfn[u]>dfn[v])swap(u,v);
	s2::update(1,1,n,dfn[u],dfn[v],val);
}
inline int qmin(int u,int v){
	int res=n+1;
	for(;top[u]^top[v];u=fa[top[u]]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		chkmin(res,s2::qry(1,1,n,dfn[top[u]],dfn[u]));
	}
	if(dfn[u]>dfn[v])swap(u,v);
	chkmin(res,s2::qry(1,1,n,dfn[u],dfn[v]));
	return res;
}
inline int qmax(int u,int v){
	int res=0;
	for(;top[u]^top[v];u=fa[top[u]]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		chkmax(res,s2::qry(1,1,n,dfn[top[u]],dfn[u]));
	}
	if(dfn[u]>dfn[v])swap(u,v);
	chkmax(res,s2::qry(1,1,n,dfn[u],dfn[v]));
	return res;
}
int tr[maxn],tl[maxn];
vector<int>ban[maxn];
void solve(){
	cin>>n>>zsy;
	F(_,1,n-1){
		int u,v;cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
	}
	dfs(1),dfs1(1,1);
	F(i,1,zsy){
		int l,r;cin>>l>>r,qu[r].push_back(mkp(l,i));
	}
	seg::build(1,1,n);
	G=[&](int x,int y){ return min(x,y); };
	F(i,1,n<<2)s2::t[i]=s2::tag[i]=0;
	F(i,2,n)tl[i]=qmin(i-1,i),linkupd(i-1,i,i-1);
	G=[&](int x,int y){ return max(x,y); };
	F(i,1,n<<2)s2::t[i]=n+1,s2::tag[i]=0;
	dF(i,n-1,1)tr[i]=qmax(i,i+1),linkupd(i,i+1,i+1);
	F(i,1,n-1)if(tr[i])ban[tr[i]].push_back(i);
	F(i,1,n){
		for(int j:ban[i])seg::update1(1,1,n,j);
		seg::update2(1,1,n,tl[i]+1,i,1);
		for(auto&[x,id]:qu[i])ans[id]=seg::query(1,1,n,x,i);
	}
	F(i,1,zsy)cout<<ans[i]<<'\n';
}
bool ED;
signed main(){
	fre(); int zsy=1;
	F(____,1,zsy)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ 20251102_t3.cpp -o a -std=c++14 -O2 -Wl,--stack=536870912
```
