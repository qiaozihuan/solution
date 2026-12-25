$O(n^2)$ 做法，比大部分 $O(n^3)$ 都短。

前置芝士：树的拓扑序数量为 $\dfrac{n!}{\prod\limits_u siz_u}$。

考虑对每对点 $(u,v)$ 算贡献，显然要么无祖先关系，要么有父子关系。

如果有父子关系，相当于把它们合并成一个点，并把 $v$ 的儿子挂到 $u$ 上，对新树拓扑序计数。

这样操作对树的影响如下：

- $n\gets n-1$；
- $u$ 到根的链的 $siz$ 减小了 $1$。

这是好做的，dfs 一遍就能算出来，乘原来的贡献再除掉新的贡献。

如果无祖先关系，直接合并两个点会变成 DAG 做不了。考虑确定两个点到 LCA 所有点的拓扑序，这些点按拓扑序串起来连成一条链，这时候再把 $u,v$ 合并就仍然是一棵树。

这样操作对树的影响如下：

- $n\gets n-1$；
- LCA 到根的链的 $siz$ 减小 $1$；
- $u,v$ 合并成一个点，新点大小是 $siz_u+siz_v-1$。
- 设 $u$ 到 LCA 链上的点为 $x$，此时 $v$ 到 LCA 链上一个标记的点为 $y$，$x$ 新点的大小是 $siz_x+siz_y-1$；
- $v$ 到 LCA 链上同理。

发现 $u,v$ 到链的贡献可以递推给儿子。设 $f_{u,v}$ 为当前走到 $u,v$，所有拓扑序的贡献之和。初值是 LCA 的两个不同儿子设为 LCA 到根的贡献。有转移：

- $u$ 转移到儿子 $w$，$f_{w,v}\gets f_{u,v}\cdot\dfrac{siz_u}{siz_u+siz_v-1}$；
- $v$ 转移到儿子 $w$，$f_{u,w}\gets f_{u,v}\cdot\dfrac{siz_v}{siz_u+siz_v-1}$。

注意统计答案要把 $u,v$ 合并的贡献算上。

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
const int N=210,INF=0x3f3f3f3f,MOD=1e9+7;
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
int n,s,id,hd[N],fc[N],iv[N],f[N],g[N][N];
struct EDGE {int to,ne;} e[N*2];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
int tt,idx,sz[N],rk[N],F[N];
void dfs0(int u,int fa) {
	sz[u]=1,rk[++idx]=u,F[u]=fa;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs0(v,u),sz[u]+=sz[v];
	cmul(tt,iv[sz[u]]);
}
int as;
void dfs(int u,int fa) {
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) {
		if(sz[v]>1) f[v]=vmul(f[u],vmul(sz[v],iv[sz[v]-1]));
		cadd(as,vmul(vmul(f[u],abs(u-v)),sz[v]));
		dfs(v,u);
	}
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) for(int j=e[i].ne,w;j;j=e[j].ne) if((w=e[j].to)!=fa)
		cadd(g[v][w],f[u]);
}
void QwQ() {
	n=rd(),s=rd();
	for(int i=1,u,v;i<n;i++) u=rd(),v=rd(),add(u,v),add(v,u);
	fc[0]=1;
	for(int i=1;i<=n;i++) fc[i]=vmul(fc[i-1],i);
	iv[1]=1;
	for(int i=2;i<=n;i++) iv[i]=vmul(iv[MOD%i],MOD-MOD/i);
	tt=fc[n-1],dfs0(s,0);
	f[s]=vmul(n,iv[n-1]),dfs(s,0);
	for(int i=1;i<=n;i++) for(int j=i+1;j<=n;j++) if(g[rk[i]][rk[j]]) {
		int u=rk[i],v=rk[j];
		int tu=vmul(g[u][v],vmul(iv[sz[u]+sz[v]-1],sz[u]));
		int tv=vmul(g[u][v],vmul(iv[sz[u]+sz[v]-1],sz[v]));
		cadd(as,vmul(vmul(g[u][v],abs(u-v)*2),vmul(iv[sz[u]+sz[v]-1],vmul(sz[u],sz[v]))));
		for(int o=hd[u],w;o;o=e[o].ne) if((w=e[o].to)!=F[u]) cadd(g[w][v],tu);
		for(int o=hd[v],w;o;o=e[o].ne) if((w=e[o].to)!=F[v]) cadd(g[u][w],tv);
	}
	wr(vmul(as,tt),"\n");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	int T=1; while(T--) QwQ();
}
```
