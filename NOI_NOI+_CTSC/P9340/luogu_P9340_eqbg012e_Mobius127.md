[题传](https://www.luogu.com.cn/problem/P9340)

连通块大小 = 边数 + 连通块个数

那么边数珂以转化为虚树上的边权和（边权为 $dep_{y}-dep_{x}$），连通块个数就是 1。

静态区间询问，设分治区间为 $[l,r]$，待处理询问 $[x, y]$。

考虑一条边 $e$ 什么时候有贡献，在其的两侧的点集 $In, Out$ 中，对于某个询问 $[x, y]$，都至少有一个点在 $[x, y]$ 中。

不妨标记 $[l, mid]$ 的点为黑点，$(mid, r]$ 的点为白点，一侧最大的黑点编号 $\ge x$，另一侧最小白点编号 $\le y$，如果直接用 $In, Out$ 的两侧限制进行四维数点珂以~~轻松~~做到 $O(n\log^4 n)$。

考虑剪枝，两侧同时限制太过于麻烦，若 $e$ 两侧分别存在一个黑点 $b$ 和白点 $w$，当询问包含 $b, w$ 时 $e$ 就必然会被选上，注意到我们猫树分治时处理的询问必然是跨过了 $mid, mid+1$ 的，而这两个点正好又是一黑一白，于是对于 $e$ 只需要考察 $mid, mid+1$ 是否在同一侧，若异侧则 $e$ 一定会被选择，否则只需要考察另一侧是否满足 $\max_{p\in black}id_{p}\ge x \vee \min_{p\in white} id_{p}\le y$，这个容斥后是珂以用二维数点解决的。

复杂度 $T(n)=2T(n/2)+O(n\log n) \Longrightarrow  T(n)=O(n\log^2 n)$。

```cpp
#include <stdio.h>
#include <algorithm>
#include <string.h>
#include <cctype>
#include <vector>
#include <queue>
#include <bitset>
#include <cmath>
#include <set>
#define vi vector<int>
#define pb push_back
#define mp make_pair
#define st first
#define nd second
using namespace std;
typedef long long ll;
typedef pair <int, int> Pii;
const int INF=0x3f3f3f3f;
const int cp=998244353;
inline int mod(int x){if(x>=cp) x-=cp;if(x<0) x+=cp;return x;}
inline void plust(int &x, int y){x=mod(x+y);return ;}
inline void minut(int &x, int y){x=mod(x-y);return ;}
inline int read(){
	char ch=getchar();int x=0, f=1;
	while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
inline void write(int x){
    if(x<0) putchar('-'), x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
inline int ksm(int a, int b=cp-2){
	int ret=1;
	for(; b; b>>=1, a=1ll*a*a%cp)
		if(b&1) ret=1ll*ret*a%cp;
	return ret;
}
const int N=1e5+5;
int n, m, cnt, Q, a[N], ST[20][N], dfn[N], ed[N], fa[N], dep[N];
struct Ask{int ans, l, r;}q[N];vi G[N];
void dfs(int x){ST[0][dfn[x]=++cnt]=x;for(auto v:G[x]) if(!dep[v]) dep[v]=dep[fa[v]=x]+1, dfs(v);ed[x]=cnt;}
bool cmp(int x, int y){return dep[x]<dep[y];}
int chk(int x, int y){return cmp(x, y)?x:y;}
bool cmb(int x, int y){return dfn[x]<dfn[y];}
int LCA(int x, int y){
	if(!x||!y) return x+y;
	if(x==y) return x;x=dfn[x], y=dfn[y];if(x>y) swap(x, y);
	int k=__lg(y-x);return fa[chk(ST[k][x+1], ST[k][y-(1<<k)+1])];
}
int tot, top, sta[N<<1], els, b[N], w[N], B[N], W[N];vi T[N];
struct node{int x, y, v;bool operator < (const node &X){return x<X.x;}}pt[N<<1];
void pre(int x){for(auto v:T[x]) pre(v), els+=dep[v]-dep[x], B[x]=max(B[x], B[v]), W[x]=min(W[x], W[v]);}
void calc(int x, int mid, int Bb=0, int Ww=m+1){
	vi bpr, bsf, wpr, wsf;int Ts=T[x].size();
	bpr.resize(Ts, 0), bsf.resize(Ts, 0);
	wpr.resize(Ts, m+1), wsf.resize(Ts, m+1);
	for(int i=1; i<=Ts-1; ++i) bpr[i]=max(bpr[i-1], B[T[x][i-1]]);
	for(int i=Ts-2; i>=0; --i) bsf[i]=max(bsf[i+1], B[T[x][i+1]]);
	for(int i=1; i<=Ts-1; ++i) wpr[i]=min(wpr[i-1], W[T[x][i-1]]);
	for(int i=Ts-2; i>=0; --i) wsf[i]=min(wsf[i+1], W[T[x][i+1]]);
	for(int i=0; i<Ts; ++i){
		int v=T[x][i];
		int bb=max(max(Bb, b[x]), max(bpr[i], bsf[i]));
		int ww=min(min(Ww, w[x]), min(wpr[i], wsf[i]));
		calc(v, mid, bb, ww);
		int m0=(dfn[v]<=dfn[a[mid]]&&dfn[a[mid]]<=ed[v]);
		int m1=(dfn[v]<=dfn[a[mid+1]]&&dfn[a[mid+1]]<=ed[v]);
		if(m0==m1) pt[++tot]=(node){m0?bb:B[v], m1?ww:W[v], dep[v]-dep[x]};
	}
	vi ().swap(T[x]);
}
#define lowbit(x) (x&(-x))
int bit[N];
void add(int x, int t){for(++x; x<=m+2; x+=lowbit(x)) bit[x]+=t;return  ;}
int query(int x, int r=0){for(++x; x; x-=lowbit(x)) r+=bit[x];return r;}
#undef lowbit
void work(int l, int r, vi &qe){
	int mid=l+r>>1;els=top=tot=0;
	for(int i=l; i<=r; ++i) sta[++top]=a[i];sort(sta+1, sta+top+1, cmb);
	for(int i=1; i<r-l+1; ++i) sta[++top]=LCA(sta[i], sta[i+1]);
	sort(sta+1, sta+top+1, cmb);top=unique(sta+1, sta+top+1)-sta-1;
	for(int i=1; i<top; ++i) T[LCA(sta[i], sta[i+1])].pb(sta[i+1]);
	for(int i=l; i<=mid; ++i) B[a[i]]=b[a[i]]=i;
	for(int i=r; i>mid; --i) W[a[i]]=w[a[i]]=i;
	pre(sta[1]), calc(sta[1], mid);sort(pt+1, pt+tot+1);int x=1;
	for(auto v:qe){
		while(x<=tot&&pt[x].x<q[v].l) add(pt[x].y, pt[x].v), ++x;
		q[v].ans=els-query(m+1)+query(q[v].r);
	}
	for(int i=1; i<x; ++i) add(pt[i].y, -pt[i].v);
	for(int i=1; i<=top; ++i) b[sta[i]]=B[sta[i]]=0, w[sta[i]]=W[sta[i]]=m+1;
}
void solve(int l, int r, vi &qe){
	if(l==r) return ;int mid=l+r>>1;vi L, M, R;
	for(auto v:qe) if(q[v].r<=mid) L.pb(v);
	else if(q[v].l>mid) R.pb(v);else M.pb(v);
	solve(l, mid, L);solve(mid+1, r, R);
	if(M.size()) work(l, r, M);
}
bool cmd(int x, int y){return q[x].l<q[y].l;}
signed main(){
	n=read(), m=read(), Q=read();vi tmp;
	for(int i=2, a, b; i<=n; ++i)
		a=read(), b=read(), G[a].pb(b), G[b].pb(a);
	for(int i=1; i<=m; ++i) a[i]=read();
	for(int i=1; i<=n; ++i) b[i]=B[i]=0, w[i]=W[i]=m+1;
	for(int i=1; i<=Q; ++i) q[i].l=read(), q[i].r=read(), tmp.pb(i);
	dfs(dep[1]=1);
	for(int i=1; i<=__lg(n); ++i) 
		for(int x=1; x+(1<<i)-1<=n; ++x) 
			ST[i][x]=chk(ST[i-1][x], ST[i-1][x+(1<<i-1)]);
	sort(tmp.begin(), tmp.end(), cmd);
	solve(1, m, tmp);
	for(int i=1; i<=Q; ++i) printf("%d\n", q[i].ans+1);
	return 0;
}
```
