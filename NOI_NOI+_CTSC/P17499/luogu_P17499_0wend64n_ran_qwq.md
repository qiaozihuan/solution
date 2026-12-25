记录一下 bitset 转置求 $1$ 的个数这个 trick。

---

看到 DAG 可达性只能 bitset。先求出 $bu_{u,i}$ 表示询问 $i$ 能否到达点 $u$。然后修改等价于给定一共 $O(n+q)$ 个形如 $(l,r,u,c)$ 的区间，表示 $u$ 可达且在 $[l,r]$ 范围内的询问有颜色 $c$。于是可以求出 $bc_{c,i}$ 表示颜色 $c$ 在询问 $i$ 可达点中出现。我们要对 $bc$ 的每列求 $1$ 的个数。

考虑分治，目前求颜色 $[L,R]$ 的数量，维护 log 个 bitset 表示总和的二进制每一位是多少。合并左右区间用二进制运算模拟加法，具体就是从低到高算，$A \operatorname{xor} B$ 表示当前位，$A\operatorname{and} B$ 表示进位。

发现开一个 $10^{10}$ 的 bitset 就炸空间了，用五彩斑斓的世界的方法对询问分块，每块单独做。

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
const int N=1.5e5+10,B=15000,BB=B+10,L=20,INF=0x3f3f3f3f,MOD=998244353;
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
int n,m,q,tt,a[N],lg[N];
bitset<BB> bu[N],bc[N],bp[N];
//bu[i][j]:i能否被询问j到达 bc[i][j]:颜色i能否被询问j到达
vi g[N],h[N];
struct NODE {int o,x,y;} p[N];
int idx,rk[N],in[N],vs[N],ps[N];
void topo() {
	queue<int> q;
	for(int i=1;i<=n;i++) in[i]=h[i].size();
	for(int i=1;i<=n;i++) if(!in[i]) q.push(i);
	while(q.size()) {
		int u=q.front(); q.pop();
		rk[++idx]=u;
		for(int v:g[u]) if(!--in[v]) q.push(v);
	}
}
bitset<BB> tmp[L][L];
void sol(int l,int r,int d) {
	if(l==r) return tmp[d][0]=bc[l],void();
	int md=l+r>>1;
	sol(l,md,d+1);
	int a=lg[md-l+1]+1,b=lg[r-md]+1,c=lg[r-l+1]+1;
	bitset<BB> A[c],B[c];
	for(int i=0;i<a;i++) A[i]=tmp[d+1][i];
	sol(md+1,r,d+1);
	for(int i=0;i<b;i++) B[i]=tmp[d+1][i];
	bitset<BB> C;
	for(int i=0;i<c;i++) {
		bitset<BB> X=A[i]^B[i];
		tmp[d][i]=X^C;
		C=(A[i]&B[i])|(X&C);
	}
//	wr(l," "),wr(r,"\n");
//	for(int i=c-1;~i;i--,puts("")) for(int j=1;j<=q;j++) wr(tmp[d][i][j]);
}
int as[N];
void QwQ() {
	n=rd(),m=rd();
	lg[0]=-1;
	for(int i=1;i<=n;i++) lg[i]=lg[i>>1]+1;
	lg[0]=0;
	for(int i=1;i<=n;i++) a[i]=rd();
	for(int u,v;m--;) u=rd(),v=rd(),g[u].pb(v),h[v].pb(u);
	topo();
	q=rd();
	for(int i=1;i<=q;i++) {
		p[i]={rd(),rd()};
		if(p[i].o==1) p[i].y=rd();
	}
	for(int i=1;i<=B;i++) bp[i]=bp[i-1],bp[i][i]=1;
	tt=(q-1)/B+1;
	for(int t=1;t<=tt;t++) {
		int L=(t-1)*B+1,R=min(q,t*B);
		for(int i=1;i<=n;i++) bu[i].reset(),bc[i].reset();
		for(int i=L;i<=R;i++) {
			if(p[i].o==2) bu[p[i].x][i-L+1]=1;
			else vs[p[i].x]=1;
		}
		for(int i=1;i<=n;i++) {
			int u=rk[i];
			if(!vs[u]) bc[a[u]]|=bu[u];
			for(int v:g[u]) bu[v]|=bu[u];
		}
		for(int i=L;i<=R;i++) if(p[i].o==1) {
			int bg=ps[p[i].x]?ps[p[i].x]-L+1:1,ed=i-L;
			if(bg<=ed) bc[a[p[i].x]]|=(bp[ed]^bp[bg-1])&bu[p[i].x];
			a[p[i].x]=p[i].y,ps[p[i].x]=i;
		}
		for(int i=L;i<=R;i++) if(ps[p[i].x]==i) {
			int bg=i-L+1,ed=R-L+1;
			if(bg<=ed) bc[a[p[i].x]]|=(bp[ed]^bp[bg-1])&bu[p[i].x];
			ps[p[i].x]=vs[p[i].x]=0;
		}
//		for(int i=1;i<=n;i++,puts("")) for(int j=L;j<=R;j++) wr(bc[i][j]);
		sol(1,n,1);
		for(int j=0;j<lg[n]+1;j++) for(int i=L;i<=R;i++) if(p[i].o==2) as[i]+=tmp[1][j][i-L+1]<<j;
	}
	for(int i=1;i<=q;i++) if(p[i].o==2) wr(as[i],"\n");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	int T=1; while(T--) QwQ();
}
```
:::
