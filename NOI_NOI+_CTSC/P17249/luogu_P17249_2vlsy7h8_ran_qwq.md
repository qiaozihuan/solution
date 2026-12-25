写吐了。

先编一个 $O(n^3)$ 暴力出来。设一个连通块可能成为直径端点数量为 $c_i$，直径条数为 $f_i$，当前连通块数量为 $m$。枚举起点终点的连通块 $x,y$，答案为

$$\sum\limits_{x<y}c_x\times c_y\times\prod\limits_{i\ne x,i\ne y}f_i\times(m-2)!$$

特判 $m=1$。

记 $S=\prod\limits_i f_i$，$g_i=\dfrac{c_i}{f_i}$，答案为

$$(m-2)!\times S\times\sum\limits_{x<y}g_x\times g_y$$

令 $T=\sum g_i$，$U=\sum g_i^2$，答案为

$$\dfrac 12\times(m-2)!\times S\times(T^2-U)$$

删除倒流成合并，如果能动态合并两个连通块并动态维护 $c$ 和 $f$ 就做完了。

考虑启发式合并，对小的连通块的每个点合并到大连通块中，每次新加一个叶子。

设以中心 $md$（任一条直径中点，若长度为奇数则中心为边，儿子为它的两个端点）为根。有如下性质：

- 一个点可能成为直径端点当且仅当到中心距离为直径长度一半。
- 一条路径是直径当且仅当两个端点都可能成为直径端点且在中心的不同子树内。
- 加入一个叶子，若原中心是点，新中心可能不变或为向该叶子偏移一步的边；若原中心是边，新中心可能不变或为该叶子一侧的点。

设一个子树可能成为直径端点的点数为 $ct_u$。显然 $f_i=ct_{md}^2-\sum\limits_{v\in\operatorname{son}(md)}ct_v^2$。

维护根的儿子集合，直接做即可。

现在的问题是计算 $g_i$ 时使用到了 $f_i$ 的逆元，但 $f_i$ 可能不存在逆元。所以还要维护 $f_i\bmod 998244353=0$ 的 $i$ 集合。分类讨论集合大小 $\ge 3,=2,=1,=0$ 的情况。

:::info[代码：]
```cpp
#include<bits/stdc++.h>
#define il inline
#define ui unsigned int
#define ll long long
#define ull unsigned ll
#define lll __int128
#define db double
#define ldb long double
#define pii pair<int,int>
#define vi vector<int>
#define vpii vector<pii>
#define fir first
#define sec second
#define gc getchar
#define pc putchar
#define pb push_back
#define lb lower_bound
#define ub upper_bound
#define pct __builtin_popcount
#define mst(a,x) memset(a,x,sizeof a)
#define mcp(a,b) memcpy(a,b,sizeof b)
using namespace std;
const int N=3e5+10,INF=0x3f3f3f3f,MOD=998244353;
const ll INFll=0x3f3f3f3f3f3f3f3f;
il int rd() {int x=0,f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il ll rdll() {ll x=0; int f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il void wr(int x) {if(x==INT_MIN) return printf("-2147483648"),void(); if(x<0) return pc('-'),wr(-x); if(x<10) return pc(x+'0'),void(); wr(x/10),pc(x%10+'0');}
il void wrll(ll x) {if(x==LLONG_MIN) return printf("-9223372036854775808"),void(); if(x<0) return pc('-'),wrll(-x); if(x<10) return pc(x+'0'),void(); wrll(x/10),pc(x%10+'0');}
il void wr(int x,const char *s) {wr(x),printf("%s",s);}
il void wrll(ll x,const char *s) {wrll(x),printf("%s",s);}
il int vmod(int x) {return x>=MOD?x-MOD:x;}
il int vadd(int x,int y) {return vmod(x+y);}
il int vsub(int x,int y) {return vmod(x-y+MOD);}
il int vmul(int x,int y) {return 1ll*x*y%MOD;}
il int qpow(int x,int y) {int r=1; for(;y;y>>=1,x=vmul(x,x)) if(y&1) r=vmul(r,x); return r;}
il void cadd(int &x,int y) {x=vmod(x+y);}
il void csub(int &x,int y) {x=vmod(x-y+MOD);}
il void cmul(int &x,int y) {x=vmul(x,y);}
il void cmax(int &x,int y) {x<y&&(x=y);}
il void cmaxll(ll &x,ll y) {x<y&&(x=y);}
il void cmin(int &x,int y) {x>y&&(x=y);}
il void cminll(ll &x,ll y) {x>y&&(x=y);}
int n,id,hd[N],lg[N],fc[N],uu[N],vv[N];
struct EDGE {int to,ne;} e[N*2];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
int idx,st[20][N],ts[20][N],d[N],L[N],R[N],rk[N],F[N];
void dfs1(int u,int fa) {
	L[u]=++idx,rk[idx]=u,st[0][idx]=L[fa],ts[0][idx]=u,d[u]=d[fa]+1,F[u]=fa;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs1(v,u);
	R[u]=idx;
}
il int cmp(int u,int v) {return (d[u]!=d[v]?d[u]<d[v]:L[u]>L[v])?u:v;}
il int lca(int u,int v) {
	u=L[u],v=L[v];
	if(u>v) swap(u,v);
	if(u==v) return rk[u];
	int k=lg[v-u];
	return rk[min(st[k][u+1],st[k][v-(1<<k)+1])];
}
il int dis(int u,int v) {return d[u]+d[v]-d[lca(u,v)]*2;}
il int jp(int u,int v) {
	assert(u!=v);
	if(L[u]<=L[v]&&R[v]<=R[u]) {
		u=L[u],v=L[v];
		int k=lg[v-u];
		return cmp(ts[k][u+1],ts[k][v-(1<<k)+1]);
	}
	return F[u];
}
int cr,ln[N],ct[N],sz[N],fa[N];
pii md[N];
vi vc[N];
ll f[N]; int g[N];
int S,T,U,V;
il int fd(int u) {return u==fa[u]?u:fa[u]=fd(fa[u]);}
il void uni(int u,int rt) {
	if(ln[rt]%2==0) {
		int x=md[rt].fir,nd=dis(u,x);
		if(nd>ln[rt]/2) {
			int y=jp(x,u),A=u==y?ct[x]:ct[x]-ct[y];
			for(int i:vc[rt]) ct[i]=0;
			ct[x]=A,ct[y]++,f[rt]=2ll*ct[x]*ct[y];
			vc[rt].clear();
			ln[rt]++,md[rt].sec=y;
		} else if(nd==ln[rt]/2) {
			ct[x]++,f[rt]+=ct[x]*2-1;
			int y=jp(x,u);
			if(!ct[y]++) vc[rt].pb(y);
			f[rt]-=ct[y]*2-1;
		}
	} else {
		int x=md[rt].fir,y=md[rt].sec,nd1=dis(u,x),nd2=dis(u,y),nd=min(nd1,nd2);
		if(nd>ln[rt]/2) {
			if(nd==nd1) {
				int z=jp(x,u);
				ct[z]=1,ct[x]=ct[z]+ct[y],f[rt]=2ll*ct[z]*ct[y];
				vc[rt]={z,y};
				ln[rt]++,md[rt]={x,0};
			} else {
				int z=jp(y,u);
				ct[z]=1,ct[y]=ct[z]+ct[x],f[rt]=2ll*ct[z]*ct[x];
				vc[rt]={z,x};
				ln[rt]++,md[rt]={y,0};
			}
		} else if(nd==ln[rt]/2) {
			if(nd==nd1) ct[x]++,f[rt]=2ll*ct[x]*ct[y];
			else ct[y]++,f[rt]=2ll*ct[x]*ct[y];
		}
	}
}
set<int> s0;
void del(int u) {
	cr-=ln[u];
	int c=ct[md[u].fir]+ct[md[u].sec];
	if(f[u]%MOD==0) {
		s0.erase(u),cmul(V,qpow(c,MOD-2));
	} else {
		int mf=qpow(f[u]%MOD,MOD-2),g=vmul(c,mf);
		csub(T,g),csub(U,vmul(g,g)),cmul(S,mf);
	}
}
void ins(int u) {
	cr+=ln[u];
	int c=ct[md[u].fir]+ct[md[u].sec];
	if(f[u]%MOD==0) {
		s0.insert(u),cmul(V,c);
	} else {
		int mf=f[u]%MOD,g=vmul(c,qpow(mf,MOD-2));
		cadd(T,g),cadd(U,vmul(g,g)),cmul(S,mf);
	}
}
int M;
int cc() {
	if(M==1) return 1;
	if(s0.size()>=3) return 0;
	int cef=fc[M-2];
	if(s0.size()==2) return vmul(cef,vmul(S,V));
	if(s0.size()==1) return vmul(cef,vmul(S,vmul(T,V)));
	cmul(cef,MOD+1>>1);
	return vmul(cef,vmul(S,vsub(vmul(T,T),U)));
}
void pdfs(int u,int f,int rc) {
	ct[u]=0;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=f&&fd(v)==rc) pdfs(v,u,rc);
}
void dfs(int u,int f,int rc,int rt) {
	uni(u,rt);
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=f&&fd(v)==rc) dfs(v,u,rc,rt);
}
int mx[N],as[N];
void QwQ() {
	n=rd();
	for(int i=1,u,v;i<n;i++) u=uu[i]=rd(),v=vv[i]=rd(),add(u,v),add(v,u);
	dfs1(1,0);
	lg[0]=-1;
	for(int i=1;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<20;i++) for(int j=1;j+(1<<i)-1<=n;j++) {
		st[i][j]=min(st[i-1][j],st[i-1][j+(1<<i-1)]);
		ts[i][j]=cmp(ts[i-1][j],ts[i-1][j+(1<<i-1)]);
	}
	fc[0]=1;
	for(int i=1;i<=n;i++) fc[i]=vmul(fc[i-1],i);
	for(int i=1;i<=n;i++) {
		md[i]={i,0},fa[i]=i;
		sz[i]=ct[i]=f[i]=g[i]=1;
	}
	S=V=1,T=U=n;
	M=n,mx[n]=n-1,as[n]=cc();
	for(int i=n-1;i;i--) {
		M=i;
		int ru=fd(uu[i]),rv=fd(vv[i]);
		if(sz[ru]>sz[rv]) swap(ru,rv),swap(uu[i],vv[i]);
		del(ru),del(rv);
		ct[ru]=0;
		for(int x:vc[ru]) ct[x]=0;
		vc[ru].clear();
		pdfs(uu[i],vv[i],ru),dfs(uu[i],vv[i],ru,rv);
		ins(rv);
		fa[ru]=rv,sz[rv]+=sz[ru];
		mx[i]=cr+i-1,as[i]=cc();
	}
	for(int i=1;i<=n;i++) wr(mx[i]," "),wr(as[i],"\n");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	int T=1; while(T--) QwQ();
}
/*
sum 1<=u<v<=m cnt[u]*cnt[v]*(m-2)!*prod[i!=u,i!=v] f[i]
O(n^3)
O(n^2)
S=prod f[i]
g[i]=cnt[i]/f[i]
=> sum 1<=u<v<=m g[u]*g[v]*(m-2)!*S
T=sum g[i]
U=sum g[i]*g[i]
=> (m-2)!/2*S*(T*T-U)

时光倒流，动态维护S,T,U，考虑启发式合并
加入一个点u，动态维护中点、中点的儿子集合、每个子树端点数量
如果等于直径，更新端点数量
如果大于直径，点转边or边转点，更新集合，端点数量
同时动态维护f[i],cnt[i]
如果f[i]没有逆元 三个:0 两个:必选u,v 一个:必选u

6
3 4
1 2
1 3
4 6
4 5
*/
```
