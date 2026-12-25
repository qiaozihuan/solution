线性做法。

$y\gets y-\operatorname{lowbit}(y)$ 相当于消掉末尾的 $1$，$y\gets y+\operatorname{lowbit}(y)$ 相当于消掉末尾的一段 $1$ 并把段前的 $0$ 设成 $1$。所以末尾 $0$ 段长度是单调上升的。

设 $x$ 有 $c$ 个后缀 $0$，则低到高第 $c+1\sim n$ 的位置我们动不了，$y$ 的这些位必须与 $x$ 相同。所以只需要考虑前 $c$ 位。

我们的最优策略是遇到单独的 $1$ 就减，遇到 $\ge2$ 个 $1$ 就加。将这种最优策略看成长度为 $c$、值域为 $\{-1,0,1\}$ 的序列，$-1$ 表示对这个位进行减操作，$1$ 表示加操作，$0$ 表示不操作。考虑形成的序列满足什么性质：

1. 序列中非 $0$ 数至多 $k$ 个。
2. 对两个相邻的位，一定不存在一正一负。因为可以把低位取反，把高位设成 $0$，操作本质相同但更优。比如 $\{-1,1\}$ 等价于 $\{1,0\}$，$\{1,-1\}$ 等价于 $\{-1,0\}$。
3. 考虑一段非 $0$ 相同数连续段，若它不顶到最高位，可以将连续段的最低位取反，剩余的数设成 $0$，将最高位（必为 $0$）的下一位设为原来这段连续段的数，操作本质相同但更优。若它顶到最高位就不能消掉，因为只能操作前 $c$ 位。比如 $\{1,1,0\}$ 等价于 $\{-1,0,1\}$，$\{-1,-1,-1,0\}$ 等价于 $\{1,0,0,-1\}$。

做到这里可以 dp 了，记录非 $0$ 数量，求答案枚举高位连续段长度。但我们可以做到更优。

答案分两种，一是高位连续段长度 $<2$，二是高位连续段长度 $\ge2$。

前者要求非 $0$ 数不能相邻。枚举非 $0$ 数个数 $i$，和后面的一个 $0$ 捆绑，这 $i$ 个数可以任取正负号，答案为

$$\sum\limits_{i=0}^{\min(c,k)}\binom{c-i+1}i\cdot2^i$$

后者枚举连续段长度 $i$ 和不在连续段中的非 $0$ 数个数 $j$。答案为

$$\sum\limits_{i=2}^{\min(c,k)}\sum\limits_{j=0}^{\min(c,k)-i}\binom{c-i-j}j\cdot2^{j+1}$$

注意连续段中的数正负号有两种可能。

考虑枚举 $j$，对应 $c-i-j$ 就是一段区间，转化为求 $\sum\limits_{i=l}^r\binom in$。直接差分+上指标求和。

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
const int N=2e5+10,INF=0x3f3f3f3f,MOD=1e9+7;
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
int n,k,fc[N],ifc[N],a[N],pw[N];
void init(int n) {
	fc[0]=pw[0]=1;
	for(int i=1;i<=n;i++) fc[i]=vmul(fc[i-1],i),pw[i]=vmul(pw[i-1],2);
	ifc[n]=qpow(fc[n],MOD-2);
	for(int i=n-1;~i;i--) ifc[i]=vmul(ifc[i+1],i+1);
}
il int C(int x,int y) {return x<y?0:vmul(fc[x],vmul(ifc[y],ifc[x-y]));}
void QwQ() {
	n=rd(),k=rd();
	for(int i=1;i<=n;i++) scanf("%1d",&a[n-i+1]);
	int ct=0;
	while(!a[ct+1]) ct++;
	int as=0,lm=min(k,ct);
	for(int i=0;i<=lm;i++) cadd(as,vmul(C(ct-i+1,i),pw[i]));
	for(int i=0;i<=lm-2;i++) {
		int l=ct-lm,r=ct-i-2;
		cadd(as,vmul(vsub(C(r+1,i+1),C(l,i+1)),pw[i+1]));
	}
	wr(as,"\n");
}
bool Med;
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
//	fprintf(stderr,"%.2fMB\n",abs(&Med-&Mbg)/1024./1024);
	init(N-10);
	int T=rd(); while(T--) QwQ();
}
```
:::
