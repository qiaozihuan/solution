提供一个[跑得飞快](https://www.luogu.com.cn/record/259307676)的 cdq + 重链剖分做法，时间复杂度 $O(q \log^2 n + n\log n)$，缺点是码量有点大。

---

首先注意到，对于一次询问的路径，**先升级这条路径上驾驶速度最低的边**，一定是最优的。也等价于，对于每个询问，升级的一定是以原驾驶速度从小到大把边排序后边集的一段**前缀**中，在这个询问路径上的边。

怎么快速求出每个询问对应的前缀呢？我们把询问离线下来，直接整体二分。以原驾驶速度从小到大把边排序，尝试升级其一段前缀，看每一个询问的路径上升级的边费用和是否小于等于 $e_i$，分成两类递归。这里把边权转点权，先重剖预处理每个路径的 lca，求边费用和是**单点加、根链查**，可转化为**子树加、单点查**，使用树状数组，是 $O(q \log^2 n + n\log n)$ 的。

这样，我们就求出了每个询问的上述的具体前缀。然后以结束点从后往前（从前往后也行）排序，双指针把每个边从升级降到不升级（不升级增到升级），用重剖就能维护出每个询问具体的最小速度了。这里也是 $O(q \log^2 n + n\log n)$ 的。

总时间复杂度 $O(q \log^2 n + n\log n)$，空间复杂度 $O(q \log n +n)$。

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db long double
#define Pii pair<int,int>
#define fi first
#define se second
#define inline
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

#define mid ((tr[id].l+tr[id].r)>>1)
#define idl (id<<1)
#define idr (id<<1|1)

using namespace std;
const int N=1e5+10;
const int rp=1e6+10;

int n,q,cnt,b[N],p[N],ans[N]; ll c[N];
int fa[N],dep[N],siz[N],son[N];//重剖用
int dfn[N],top[N];//重剖用
struct side{int u,v,la,w,nw;}e[N];//另外存边
struct node{int u,v,w,id; ll c;};//询问
struct tree{int l,r,v;}tr[N<<2];//线段树
vector<node> as;
vector<int> vt[N];
char buf[rp],*p1=buf,*p2=buf;

inline int read()//fread 快读
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline ll read_ll()//fread 快读
{
	ll x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()//fread 快读 没用到/咦
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

inline void dfs1(int x,int f)//重剖第一个 dfs
{
	fa[x]=f; dep[x]=dep[f]+1; siz[x]=1;
	for(auto a:vt[x])
		if(a!=f)
		{
			dfs1(a,x); siz[x]+=siz[a];
			if(siz[a]>siz[son[x]]) son[x]=a;
		}
}

inline void dfs2(int x,int rt)//重剖第二个 dfs
{
	dfn[x]=++cnt; top[x]=rt;
	if(!son[x]) return; dfs2(son[x],rt);
	for(auto a:vt[x]) if(!dfn[a]) dfs2(a,a);
}

__inline int lca(int u,int v)//重剖 lca
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v]) swap(u,v);
	return u;
}

__inline void upd(int x,int v) {while(x<=n) c[x]+=v,x+=x&-x;}//普通的树状数组，记得 ll
__inline ll get(int x) {ll v=0; while(x) v+=c[x],x-=x&-x; return v;}

inline void solve(int L,int R,vector<node> as)
{
	if(L>R||as.empty()) return; int mi=(L+R)>>1;
	vector<node> asl,asr; asl.clear(); asr.clear();
	for(int i=L;i<=mi;++i)
	{
		upd(dfn[e[i].u],e[i].w);//差分成子树加
		upd(dfn[e[i].u]+siz[e[i].u],-e[i].w);
	}
	for(auto a:as)
		if(get(dfn[a.u])+get(dfn[a.v])-get(dfn[a.w])*2<=a.c)//再差分，求出升级 1 ~ mi 在这条路上所需费用
			p[a.id]=mi,asr.push_back(a);//可承受，丢到右边
		else asl.push_back(a);//丢到左边
	solve(mi+1,R,asr);
	for(int i=L;i<=mi;++i)
	{
		upd(dfn[e[i].u],-e[i].w);//撤销子树加
		upd(dfn[e[i].u]+siz[e[i].u],e[i].w);
	}
	solve(L,mi-1,asl);
}

__inline bool cmp(side q,side w) {return q.la<w.la;}//边排序
__inline bool cmp2(int q,int w) {return p[q]>p[w];}//询问排序

inline void build(int id,int L,int R)//建线段树
{
	tr[id]={L,R,(int)1e9}; if(L==R) return;
	build(idl,L,mid); build(idr,mid+1,R);
}

__inline void update(int id,int x,int v)//单点改，非递归式线段树
{
	while(tr[id].l!=tr[id].r)
	{
		tr[id].v=min(tr[id].v,v);
		id=x<=mid?idl:idr;
	}
	tr[id].v=min(tr[id].v,v);
}

inline int get(int id,int L,int R)//dfn 区间查询最低驾驶速度
{
	if(tr[id].l>R||tr[id].r<L) return 1e9;
	if(L<=tr[id].l&&tr[id].r<=R) return tr[id].v;
	return min(get(idl,L,R),get(idr,L,R));
}

__inline int query(int u,int v)//重剖的查询
{
	int ans=1e9;
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		ans=min(ans,get(1,dfn[top[u]],dfn[u])); u=fa[top[u]];
	}
	if(dep[u]>dep[v]) swap(u,v);
	if(u!=v) ans=min(ans,get(1,dfn[u]+1,dfn[v]));
	return ans;
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	n=read(); build(1,1,n); int nw=n-1;
	for(int i=1;i<n;++i)
	{
		e[i]={read(),read(),read(),read(),read()};//存边
		vt[e[i].u].push_back(e[i].v);
		vt[e[i].v].push_back(e[i].u);
	}
	q=read(); dfs1(1,0); dfs2(1,1);//重剖两次 dfs
	for(int i=1;i<n;++i)
		if(dep[e[i].u]<dep[e[i].v]) swap(e[i].u,e[i].v);//提前令 u 深度较大
	for(int i=1;i<=q;++i)
	{
		as.push_back({read(),read(),0,i,read_ll()});//vec 存询问
		as[i-1].w=lca(as[i-1].u,as[i-1].v);//求出 lca
	}
	sort(e+1,e+n,cmp); solve(1,n-1,as);//边排序，整体二分
	for(int i=1;i<=n;++i) b[i]=i; sort(b+1,b+n+1,cmp2);//对询问按可升级前缀排序
	for(int i=1;i<n;++i) update(1,dfn[e[i].u],e[i].nw);
	for(int i=1;i<=q;++i)
	{
		while(nw>=1&&nw>p[b[i]])//双指针
			update(1,dfn[e[nw].u],e[nw].la),--nw;
		ans[b[i]]=query(as[b[i]-1].u,as[b[i]-1].v);
	}
	for(int i=1;i<=q;++i) cout<<ans[i]<<"\n";
	return 0;
}
/*
巡る巡る言葉の欠片
いつか今日が笑える時までさ
浮かぶ浮かぶ心の隙間
じゃあねふわり包みこんだらいいのってさ
*/
```
