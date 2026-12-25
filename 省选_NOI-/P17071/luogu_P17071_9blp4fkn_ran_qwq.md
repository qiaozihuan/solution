转化为要求字典序最大。

倍增预处理出 $f_{i,j}$ 表示 $j$ 号点跳 $2^i$ 步到达的点，$h_{i,j}$ 表示跳 $2^i$ 步形成的字符串的哈希值。

统计答案时打一遍擂台，$x$ 和 $y$ 比较时二分出第一个不同的位置，然后取该位置较大的。如果 $x$ 和 $y$ 字符串不相等的话，不同的位置一定在 $n$ 步以内。

如何二分？初始令 $x'\gets x,y'\gets y$，然后 $i$ 从大到小扫，如果 $h_{i,x'}=h_{i,y'}$ 就同时跳 $2^i$ 格，否则不动。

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
const int N=1e6+10,INF=0x3f3f3f3f,MOD=998244353,B=23333;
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
int n,a[N],ps[20][N],ID;
ull h[20][N],pw[N];
void QwQ() {
	n=rd();
	for(int i=0;i<n;i++) scanf("%1d",&a[i]);
	for(int i=0;i<20;i++) for(int j=0;j<n;j++) ps[i][j]=h[i][j]=0;
	for(int i=0;i<n;i++) ps[0][i]=(1ll*i*i+1)%n,h[0][i]=a[i];
	for(int i=1;i<20;i++) for(int j=0;j<n;j++) {
		ps[i][j]=ps[i-1][ps[i-1][j]];
		h[i][j]=h[i-1][j]*pw[1<<i-1]+h[i-1][ps[i-1][j]];
	}
	int id=0;
	for(int i=1;i<n;i++) {
		int x=i,y=id;
		if(a[x]<a[y]) continue;
		if(a[x]>a[y]) {id=i; continue;}
		for(int j=19;~j;j--) if(h[j][x]==h[j][y]) x=ps[j][x],y=ps[j][y];
		if(a[x]>a[y]) id=i;
	}
	printf("Case #"),wr(++ID,": ");
	for(int i=0;i<n;i++) wr(a[id]),id=(1ll*id*id+1)%n;
	puts("");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	pw[0]=1;
	for(int i=1;i<=N-10;i++) pw[i]=pw[i-1]*B;
	int T=rd(); while(T--) QwQ();
}
```
