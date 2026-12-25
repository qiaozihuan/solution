警示后人：单挑重现赛剩 2h 不要同时开两个题。

设三步选的点分别是 $u,v,w$，$w$ 显然选考虑 $u$ 为根 $v$ 所在子树，$v$ 为根的最大连通块。所以 $v$ 一定是删掉 $u$ 某个连通块的重心，这些连通块中找个最优的。如果有两个重心显然选任意一个都可以。

现在问题是求某个子树的重心以及原树除去某个子树的重心。

对于前者，重心是大小 $\ge \frac{|T|}2$ 的最深节点。并且 $u$ 子树的重心要么是 $u$，要么在重儿子子树内。所以 dfs 一遍，从重儿子那里继承答案，不断跳父亲直到答案大小 $\ge \frac{sz_u}2$。

对于后者，考虑以重心为根。对于根的非重儿子，重心一定为根或在重儿子内，且 $u$ 子树越小重心越浅。故先找出次重儿子的答案 $h$，非重儿子的答案一定在根到 $h$ 的路径上，在路径上二分即可。

对于根的重儿子，重心一定为根或在次重儿子内，求答案过程类似。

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
bool Mbg;
const int N=2e5+10,INF=0x3f3f3f3f,MOD=998244353;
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
int n,rt,id,hd[N],sz[N],F[N];
struct EDGE {int to,ne;} e[N*2];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
void dfs0(int u,int fa) {
	sz[u]=1; int mx=0;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs0(v,u),sz[u]+=sz[v],cmax(mx,sz[v]);
	if(max(mx,n-sz[u])<=n/2) rt=u;
}
void dfs1(int u,int fa) {
	sz[u]=1,F[u]=fa;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs1(v,u),sz[u]+=sz[v];
}
int A[N],B[N],mx[N],bl[N];
void dfs2(int u,int fa) {
	int sn=0;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) {
		dfs2(v,u);
		if(sz[v]>sz[sn]) sn=v;
	}
	if(sz[u]==1) A[u]=u;
	else {
		A[u]=A[sn];
		while(sz[A[u]]*2<sz[u]) A[u]=F[A[u]];
	}
	mx[u]=sz[sn];
}
int ln,tt; pii sq[N],cp[N];
void dfs3(int u,int fa) {
	if(sz[sq[ln].sec]*2<n-sz[u]) B[u]=rt;
	else {
		int ps=lb(sq+1,sq+1+ln,pii{n-sz[u]+1>>1,0})-sq;
		B[u]=sq[ps].sec;
	}
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs3(v,u);
}
void dfs4(int u,int fa) {
	B[u]=rt;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs4(v,u);
}
void dfs5(int u,int fa) {
	bl[u]=1;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs5(v,u);
}
void QwQ() {
	n=rd();
	for(int i=1,u,v;i<n;i++) u=rd(),v=rd(),add(u,v),add(v,u);
	dfs0(1,0),dfs1(rt,0);
	int fi=0,se=0;
	for(int i=hd[rt],v;i;i=e[i].ne) {
		v=e[i].to;
		if(sz[v]>sz[fi]) se=fi,fi=v;
		else if(sz[v]>sz[se]) se=v;
	}
	dfs2(rt,0);
	for(int i=hd[rt],v;i;i=e[i].ne) {
		v=e[i].to;
		if(v==fi) {
			ln=0,dfs5(v,rt);
			if(sz[se]*2>=n-sz[fi]) {
				B[v]=se,sq[ln=1]={sz[se],se};
				while(1) {
					int sn=0;
					for(int i=hd[B[v]],w;i;i=e[i].ne) if((w=e[i].to)!=F[B[v]]) {
						if(sz[w]>sz[sn]) sn=w;
					}
					if(sz[sn]*2<n-sz[fi]) break;
					B[v]=sn,sq[++ln]={sz[sn],sn};
				}
				reverse(sq+1,sq+1+ln),dfs3(v,rt);
			} else dfs4(v,rt);
		} else {
			ln=0;
			if(sz[fi]*2>=n-sz[se]) {
				B[v]=fi,sq[ln=1]={sz[fi],fi};
				while(1) {
					int sn=0;
					for(int i=hd[B[v]],w;i;i=e[i].ne) if((w=e[i].to)!=F[B[v]]) {
						if(sz[w]>sz[sn]) sn=w;
					}
					if(sz[sn]*2<n-sz[se]) break;
					B[v]=sn,sq[++ln]={sz[sn],sn};
				}
				reverse(sq+1,sq+1+ln),dfs3(v,rt);
			} else dfs4(v,rt);
			tt=ln;
			for(int i=1;i<=ln;i++) cp[i]=sq[i];
		}
	}
	ln=tt;
	for(int i=1;i<=ln;i++) sq[i]=cp[i];
	for(int i=hd[rt],v;i;i=e[i].ne) if((v=e[i].to)!=fi&&v!=se) {
		if(ln) dfs3(v,rt);
		else dfs4(v,rt);
	}
	int as=0;
	for(int u=1;u<=n;u++) {
		int rs=0;
		for(int i=hd[u],v;i;i=e[i].ne) {
			v=e[i].to;
			if(v!=F[u]) {
				int w=A[v];
				cmax(rs,sz[v]-max(mx[w],sz[v]-sz[w]));
			} else {
				int w=B[u];
				if(w==rt) {
					if(bl[u]) cmax(rs,n-max(sz[u]+sz[se],sz[fi]));
					else cmax(rs,n-sz[u]-sz[fi]);
				} else cmax(rs,n-sz[u]-max(mx[w],n-sz[u]-sz[w]));
			}
		}
		cmax(as,n-rs);
	}
	wr(as,"\n");
}
bool Med;
signed main() {
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
//	fprintf(stderr,"%.2fMB\n",abs(&Med-&Mbg)/1024./1024);
	int T=1; while(T--) QwQ();
}
```
:::
