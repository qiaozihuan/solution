对一个位置操作一次等价于把后面一段非 $0$ 的数以及下一个 $0$ 加上 $1$。

一个位置操作次数越多，收益越大。所以一定只会重复操作一个位置，否则把收益较小的操作叠到收益较大的操作更优。

注意到操作位置一定是原来的某个 $t$，否则往前挪更优。因此可以写出 $O(n^2)$ 暴力，不断往右走对每个空隙考虑，如果不够了就停下来。

从左往右扫，最后一次操作的区间右端点是单增的，因此直接双指针维护加到哪里，以及当前区间的长度和。操作位置往右走会把一些区间删空，还会截取一些区间的一段开头，要把这些贡献减去。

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
#define int long long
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
int n,m,ln,ps[N];
pii p[N],q[N];
il ll S(int l,int r) {
//	wr(l," "),wr(r,"\n");
	return 1ll*r*(r+1)/2-1ll*(l-1)*l/2;
}
void QwQ() {
	n=rd(),m=rd(),ln=0;
	for(int i=1;i<=n;i++) p[i].sec=rd();
	for(int i=1;i<=n;i++) p[i].fir=rd(),ps[i]=0;
	sort(p+1,p+1+n),p[n+1].fir=3e9;
	ll od=0,sm=0;
	for(int i=1,l=p[1].fir,r=0;i<=n;i++) {
		sm+=p[i].sec;
		int d=p[i+1].fir-p[i].fir;
		if(sm<d) od+=1ll*sm*(sm+1)/2,r=ps[i]=p[i].fir+sm-1,q[++ln]={l,r},sm=0,l=p[i+1].fir;
		else od+=S(sm-d+1,sm),sm-=d;
	}
//	for(int i=1;i<=ln;i++) wr(q[i].fir," "),wr(q[i].sec," ");
	q[ln+1].fir=3e9;
	ll as=0,cr=0;
	for(int i=1,j=1,k=0,x=q[1].sec;i<=n;i++) {
		while(j<=ln&&k<m) {
			cmax(x,q[j].sec);
			if(q[j].sec<p[i].fir) {j++; continue;}
			ll nm=q[j+1].fir-x-1;
			if(nm>=0) {
				if(k+nm<=m) k+=nm,cr+=S(x-p[i].fir+2,q[j+1].fir-p[i].fir);
				else {
					cr+=S(x-p[i].fir+2,x-p[i].fir+m-k+1),x+=m-k,k=m;
					break;
				}
			}
			j++;
		}
		cmaxll(as,cr);
		if(!ps[i]) cr-=1ll*k*(p[i+1].fir-p[i].fir);
		else {
			int nm=p[i+1].fir-ps[i]-1,kk=min(k,nm);
			cr-=S(ps[i]-p[i].fir+2,ps[i]-p[i].fir+kk+1);
			k-=kk;
			cr-=1ll*k*(p[i+1].fir-p[i].fir);
		}
//		wr(k," "),wr(cr," "),wr(x,"\n");
	}
	wrll(as+od,"\n");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	int T=rd(); while(T--) QwQ();
}
```
:::
