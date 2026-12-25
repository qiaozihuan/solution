我有 greedy 症。

按 $x$ 从右到左扫描线，考虑给每个左上角匹配一个右下角。如果当前左上角的右下方有多个右下角，就找 $y$ 坐标最小的。如果匹配了一个 $y$ 坐标不是最小的，那么 $y$ 坐标更小的会被形成的矩形挡住，一定不优。

![](https://cdn.luogu.com.cn/upload/image_hosting/1hqs3rpe.webp)

如图，黑色和蓝色代表左上角，红色代表右下角，选灰色矩形最优。若选绿色矩形，橙色矩形会被挡住。

然后考虑怎么判定构造出来的最优策略是否真的合法。

将矩形边界看成 $2n$ 横 $2n$ 竖的线段。手玩一下不合法无非两种情况：

1. 有两条本质不同的同向线段有交。如果矩形是 $1\times x$ 的就有两条本质不同的线段。
2. 所有不同向线段交点数 $>4n$。正常来说一个矩形会产生四个交点，如果多了就说明存在两个矩形有交。

二维数点问题。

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
int n,lx,ly,dx[N],dy[N],X[N],Y[N],a[N];
vi vp[N],vq[N];
set<pii> st;
vpii lix[N],liy[N],vr[N];
struct BIT {
	int c[N];
	il int lbt(int id) {return id&-id;}
	il void upd(int id,int k) {for(;id<=ly;id+=lbt(id)) c[id]+=k;}
	il int qry(int id) {int r=0; for(;id;id-=lbt(id)) r+=c[id]; return r;}
} bit;
void QwQ() {
	n=rd();
	for(int i=1;i<=n*2;i++) X[i]=dx[i]=rd(),Y[i]=dy[i]=rd();
	sort(dx+1,dx+1+n*2),lx=unique(dx+1,dx+1+n*2)-dx-1;
	sort(dy+1,dy+1+n*2),ly=unique(dy+1,dy+1+n*2)-dy-1;
	for(int i=1;i<=n*2;i++) X[i]=lb(dx+1,dx+1+lx,X[i])-dx,Y[i]=lb(dy+1,dy+1+ly,Y[i])-dy;
	for(int i=1;i<=n;i++) vq[X[i]].pb(i);
	for(int i=n+1;i<=n*2;i++) vp[X[i]].pb(i);
	for(int i=lx;i;i--) {
		for(int j:vp[i]) st.insert({Y[j],j});
		for(int j:vq[i]) {
			auto it=st.lb({Y[j],0});
			if(it==st.end()) return puts("syntax error"),void();
			int k=it->sec;
			st.erase(it),a[j]=k;
		}
	}
	for(int i=1;i<=n;i++) {
		lix[X[i]].pb({Y[i],Y[a[i]]});
		lix[X[a[i]]].pb({Y[i],Y[a[i]]});
		liy[Y[i]].pb({X[i],X[a[i]]});
		liy[Y[a[i]]].pb({X[i],X[a[i]]});
	}
	for(int i=1;i<=lx;i++) {
		sort(lix[i].begin(),lix[i].end());
		for(int j=1;j<lix[i].size();j++) if(lix[i][j-1]!=lix[i][j]&&lix[i][j-1].sec>=lix[i][j].fir) return puts("syntax error"),void();
	}
	for(int i=1;i<=ly;i++) {
		sort(liy[i].begin(),liy[i].end());
		for(int j=1;j<liy[i].size();j++) if(liy[i][j-1]!=liy[i][j]&&liy[i][j-1].sec>=liy[i][j].fir) return puts("syntax error"),void();
		for(auto [l,r]:liy[i]) vr[l].pb({i,1}),vr[r+1].pb({i,-1});
	}
	ll as=0;
	for(int i=1;i<=lx;i++) {
		for(auto [x,o]:vr[i]) bit.upd(x,o);
		for(auto [l,r]:lix[i]) as+=bit.qry(r)-bit.qry(l-1);
	}
	if(as>n*4) return puts("syntax error"),void();
	for(int i=1;i<=n;i++) wr(a[i]-n,"\n");
}
signed main() {
//	freopen("rectangle.in","r",stdin),freopen("rectangle.out","w",stdout);
	int T=1; while(T--) QwQ();
}
```
:::
