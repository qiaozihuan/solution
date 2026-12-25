把 $X$ 看作 $1$，把 $Y$ 看作 $2$，其他看作 $0$。如果初始合法输出 $0$，如果有 $1$ 和 $2$ 但没有 $0$ 输出 $-1$。

考虑将每个数钦定它可移动或者不可移动，分别记为红色和蓝色，我们要最小化红色数量。

### 如果蓝色的 $1$ 和 $2$ 都存在

把所有蓝色拿出来，相邻两个蓝色的 $(1,2)$ 或 $(2,1)$ 必须在中间插入一个红色的 $0$。所以要求相邻蓝色不合法对数量不超过红色 $0$ 数量。

而对于红色的 $1$（或 $2$），可以放在蓝色的 $1$（或 $2$）旁边，对合法性不造成影响。

结合数据范围考虑 dp，设 $f_{i,j,0/1,0/1,0/1/2}$ 为前 $i$ 个数，红色 $0$ 数量减去蓝色不合法对数量等于 $j$，当前有没有 $1$，当前有没有 $2$，上一个蓝色数是多少。转移简单。

### 如果不存在蓝色的 $1$

考虑去除序列中的 $1$。如果首尾有 $0$ 或者存在相邻两个 $0$，可以所有 $1$ 插进去，答案为 $cnt_1$。否则要把一个 $0$ 放到开头，再将所有 $1$ 放到 $0$ 前面，答案为 $cnt_1+1$。

### 如果不存在蓝色的 $2$

和不存在蓝色的 $1$ 类似。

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
const int N=5010,INF=0x3f3f3f3f,MOD=998244353;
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
int n,x,y,a[N],f[2][N*2][2][2][3];
void QwQ() {
	n=rd(),x=rd(),y=rd();
	int F=0,G=0;
	for(int i=1;i<=n;i++) {
		int t=rd();
		if(t==x) a[i]=1;
		else if(t==y) a[i]=2;
		else a[i]=0,G=1;
		F|=a[i]+a[i-1]==3;
	}
	if(!F) return wr(0,"\n");
	if(!G) return wr(-1,"\n");
	mst(f,0x3f),f[0][n][0][0][0]=0;
	for(int i=1,o=1;i<=n;i++,o^=1) {
		mst(f[o],0x3f);
		for(int j=n-i;j<=n+i;j++) for(int x=0;x<2;x++) for(int y=0;y<2;y++) for(int z=0;z<3;z++) {
			cmin(f[o][j+(!a[i])][x][y][z],f[o^1][j][x][y][z]+1);
			cmin(f[o][j-(z+a[i]==3)][x|(a[i]==1)][y|(a[i]==2)][a[i]],f[o^1][j][x][y][z]);
		}
	}
	int as=INF;
	for(int i=n;i<=n*2;i++) for(int z=0;z<3;z++) cmin(as,f[n&1][i][1][1][z]);
	for(int x=1;x<=2;x++) {
		int ls=0,ct=0,fg=1;
		for(int i=1;i<=n;i++) {
			if(a[i]==x) ct++;
			else {
				if(!a[i]&&!ls) fg=0;
				ls=a[i];
			}
		}
		if(!ls) fg=0;
		cmin(as,ct+fg);
	}
	wr(as,"\n");
}
bool Med;
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
//	fprintf(stderr,"%.2fMB\n",abs(&Med-&Mbg)/1024./1024);
	int T=1; while(T--) QwQ();
}
```
:::
