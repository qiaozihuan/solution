翻转一行会把 $(i,j)$ 的纵坐标变成 $m-j+1$，翻转列同理。所以一个数只会在 $(i,j)$、$(i,m-j+1)$、$(n-i+1,m-j+1)$、$(n-i+1,j)$ 这四个格子上。如果存在这样的四个格子初始值的集合与目标集合不同就直接无解了。

如果 $n$ 是奇数，中间那行没法移走，只能翻转，如果初始和翻转之后都无序也是无解。$m$ 奇数情况同理的。所以可以把这一行一列删掉，转化成都是偶数的情况。

尝试着对每这样四个格子单独做，即要找到一组操作使得只改变这四个格子的值。手玩发现操作 `Ri Cj Ri Cj` 第 $i$ 行第 $j$ 列刚好被翻转两次，且 $(i,j)$、$(i,m-j+1)$、$(n-i+1,j)$ 会循环移位一次，$(n-i+1,m-j+1)$ 不动。

假如按顺序把左上、右上、右下、左下四个格子看成排列，操作一次排列逆序对的奇偶性不变。经过进一步手玩发现这样的操作能且仅能表示出和目标状态逆序对奇偶性相同的状态（即逆序对为奇数，因为 $1,2,4,3$ 有一个逆序对），一共 $12$ 种，详见代码。

我们还需要单独对某些行列操作来把每四个格子的逆序对奇偶性都变成奇数。逆序对奇偶性可以看成一个 $\frac n2\times\frac m2$ 的 01 矩阵。操作一行/列能将这行/列取反。求有无合法解。

变成经典问题，二分图染色即可。

$10nm$ 的限制还是很松的。

:::info[代码]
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
const int N=105,INF=0x3f3f3f3f,MOD=998244353;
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
int c,n,m,a[N][N],A[N][N];
il int gt(int x,int y) {return (x-1)*m+y;}
int id,hd[N];
struct EDGE {int to,w,ne;} e[N*N];
il void add(int u,int v,int w) {e[++id]={v,w,hd[u]},hd[u]=id;}
int cl[N],vs[N],fg;
void dfs(int u,int c) {
	cl[u]=c,vs[u]=1;
	for(int i=hd[u],v;i;i=e[i].ne) {
		if(!vs[v=e[i].to]) dfs(v,c^e[i].w);
		else if(cl[v]!=(c^e[i].w)) fg=0;
	}
}
void QwQ() {
	m=rd(),n=rd(),fg=1;
	mst(vs,0),mst(cl,0),mst(hd,0),id=0;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) a[i][j]=A[i][j]=rd();
	for(int i=1;i<=n+1>>1;i++) for(int j=1;j<=m+1>>1;j++) {
		vi A={gt(i,j),gt(i,m-j+1),gt(n-i+1,j),gt(n-i+1,m-j+1)},B={a[i][j],a[i][m-j+1],a[n-i+1][m-j+1],a[n-i+1][j]},C=B;
		sort(A.begin(),A.end()),sort(B.begin(),B.end());
		if(A!=B) return puts("IMPOSSIBLE"),void();
		if(i<=n/2&&j<=m/2) {
			int c=0;
			for(int x=0;x<4;x++) for(int y=x+1;y<4;y++) c+=C[x]>C[y];
			int o=(c&1)^1;
			add(i,j+n/2,o),add(j+n/2,i,o);
		}
	}
	for(int i=1;i<=n/2+m/2;i++) if(!vs[i]) dfs(i,0);
	if(!fg) return puts("IMPOSSIBLE"),void();
	vpii as;
	if(n&1) {
		int k=n+1>>1,F=1,G=1;
		for(int i=1;i<=m;i++) F&=a[k][i]==gt(k,i),G&=a[k][i]==gt(k,m-i+1);
		if(!F&&!G) return puts("IMPOSSIBLE"),void();
		if(G) as.pb({0,k}),reverse(a[k]+1,a[k]+1+m);
	}
	if(m&1) {
		int k=m+1>>1,F=1,G=1;
		for(int i=1;i<=n;i++) F&=a[i][k]==gt(i,k),G&=a[i][k]==gt(n-i+1,k);
		if(!F&&!G) return puts("IMPOSSIBLE"),void();
		if(G) {
			as.pb({1,k});
			for(int j=1;j<=n/2;j++) swap(a[j][k],a[n-j+1][k]);
		}
	}
	for(int i=1;i<=n/2;i++) if(cl[i]) as.pb({0,i}),reverse(a[i]+1,a[i]+1+m);
	for(int i=1;i<=m/2;i++) if(cl[i+n/2]) {
		as.pb({1,i});
		for(int j=1;j<=n/2;j++) swap(a[j][i],a[n-j+1][i]);
	}
	for(int i=1;i<=n/2;i++) for(int j=1;j<=m/2;j++) {
		vi A={a[i][j],a[i][m-j+1],a[n-i+1][m-j+1],a[n-i+1][j]},B=A;
		sort(B.begin(),B.end());
		for(int &x:A) x=lb(B.begin(),B.end(),x)-B.begin()+1;
		if(A==vi{1,2,4,3});
		if(A==vi{1,3,2,4}) for(int t=2;t;t--) as.pb({0,n-i+1}),as.pb({1,m-j+1});
		if(A==vi{1,4,3,2}) for(int t=4;t;t--) as.pb({0,n-i+1}),as.pb({1,m-j+1});
		if(A==vi{2,1,3,4}) {for(int t=2;t;t--) as.pb({1,m-j+1}),as.pb({0,i}); for(int t=2;t;t--) as.pb({0,n-i+1}),as.pb({1,m-j+1});}
		if(A==vi{2,3,4,1}) for(int t=4;t;t--) as.pb({0,i}),as.pb({1,j});
		if(A==vi{2,4,1,3}) for(int t=2;t;t--) as.pb({0,i}),as.pb({1,m-j+1});
		if(A==vi{3,1,4,2}) for(int t=2;t;t--) as.pb({0,i}),as.pb({1,j});
		if(A==vi{3,2,1,4}) for(int t=2;t;t--) as.pb({1,j}),as.pb({0,n-i+1});
		if(A==vi{3,4,2,1}) {for(int t=2;t;t--) as.pb({1,m-j+1}),as.pb({0,n-i+1}); for(int t=2;t;t--) as.pb({0,i}),as.pb({1,j});}
		if(A==vi{4,1,2,3}) for(int t=2;t;t--) as.pb({1,m-j+1}),as.pb({0,i});
		if(A==vi{4,2,3,1}) for(int t=2;t;t--) as.pb({0,n-i+1}),as.pb({1,j});
		if(A==vi{4,3,1,2}) {for(int t=2;t;t--) as.pb({1,m-j+1}),as.pb({0,i}); for(int t=2;t;t--) as.pb({0,i}),as.pb({1,j});}
	}
	printf("POSSIBLE "),wr(as.size());
	for(auto [x,y]:as) {
		if(!x) {
			printf(" R");
			reverse(A[y]+1,A[y]+1+m);
		} else {
			printf(" C");
			for(int i=1;i<=n/2;i++) swap(A[i][y],A[n-i+1][y]);
		}
		wr(y);
	}
	puts("");
	for(int i=1,idx=0;i<=n;i++) for(int j=1;j<=m;j++) assert(A[i][j]==++idx);
}
signed main() {
//	freopen("puzzle.in","r",stdin);
//	freopen("puzzle.out","w",stdout);
	int T=rd(); while(T--) QwQ();
}
```
:::
