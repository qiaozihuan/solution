也没人告诉我双 log 这么卡常啊？
### 题意
$T$ 组数据，求：
$$\sum_{i=l}^r(i-1)\sum_{j=1}^n\lceil\log_ij\rceil$$
对 $998244353$ 取模。
### 分析
首先把 $l,r$ 这个东西差分掉。

然后都有 log 了那你不得枚一下。

枚了之后考虑 $\lceil\log_ij\rceil$ 什么时候会大于等于 $k$，容易发现是 $j\in(i^{k-1},n]$ 时。

于是就变成了求：
$$\sum_{i=2}^m(i-1)\sum_{k=1}^{\lfloor\log_in\rfloor}(n-i^{k-1})$$
变换一下枚举顺序：
$$\sum_{k=1}^{\lfloor\log_2n\rfloor}\sum_{2\le i\le m,i^{k-1}\le n}(i-1)(n-i^{k-1})$$
我们把最后一个括号拆掉，把 $n$ 提到前面，柿子的两部分都比较美观。我们只需要能开高次根就可以确定 $i$ 的范围，由于 `pow()` 这东西精度感人，所以代码里用了预处理加二分。

然后前半部分只要自然数前缀和，就做好了，但是后半部分有自然数前 $n$ 项 $k$ 次幂和，拉插预处理一下系数每次再暴力求。单次询问 $O(\log^2n)$，理论可过。

~~但是实际非常卡常，所以代码里加入了一些神秘细节。~~
### 代码

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
using ull=unsigned long long;
using pii=pair<int,int>;
using pli=pair<ll,int>;
#define mkpr make_pair
#define x first
#define y second
#define popcnt __builtin_popcountll
namespace FastIO{
    static char buf[1000000],*p1=buf,*p2=buf;
    #define gc p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++;
    inline ll read() {ll res=0,w=0; char c=gc; while (!isdigit(c)) c=gc; while (isdigit(c)) res=(res<<1)+(res<<3)+(c^48),c=gc; if (w) res=-res; return res;}
    //inline void write(int x) {static int sta[35],top=0; do {sta[top++]=x%10,x/=10;}while (x); while (top) putchar(sta[--top]+48); putchar('\n');}
    inline void write(long long x) {static int sta[50],top=0; do {sta[top++]=x%10,x/=10;}while (x); while (top) putchar(sta[--top]+48); putchar('\n');}
};
using namespace FastIO;
template<class T1,class T2>inline bool Cmn(T1 &x,T2 y){return y<x?(x=y,1):0;}
template<class T1,class T2>inline bool Cmx(T1 &x,T2 y){return y>x?(x=y,1):0;}
template<class T>inline void Dbg(T *a,int l,int r){for(int i=l;i<=r;i++)cout<<a[i]<<' ';cout<<'\n';}
mt19937 rnd(time(NULL));
constexpr int inf=0x3f3f3f3f;
constexpr int maxn=2e5+5;
constexpr int maxm=1e6+5;
constexpr int mod=998244353;
constexpr int inv2=(mod+1)>>1;
constexpr int base=2137;
constexpr int V=1e9;
constexpr int H=18;
constexpr int W=64;
constexpr int Z=26;
constexpr double eps=1e-9;
inline int Redu(int x){return x-(x>=mod)*mod;}
inline void Add(int &x,int y){x=x+y-(x+y>=mod)*mod;}
inline void _Add(int &x,ll y){x=(x+y)%mod;}
inline void Del(int &x,int y){x=x-y+(x<y)*mod;}
inline void _Del(int &x,ll y){x=(x-y)%mod;x+=(x<0)*mod;}
inline int Mul(int x,int y){return 1ll*x*y%mod;}
inline int Pow(int a,int x){int s=1;for(;x;x>>=1,a=1ll*a*a%mod)if(x&1)s=1ll*s*a%mod;return s;}
bool Mem1;
int coe[W][W],a[W],dp[W];
int cc[W][W];
void lagrange(int k,int *c){
	for(int i=1;i<=k+2;i++) a[i]=Redu(a[i-1]+Pow(i,k));
	for(int i=1;i<=k+2;i++){
		int tmp=a[i];
		for(int j=1;j<=k+2;j++) if(i^j) tmp=Mul(tmp,Pow(Redu(i-j+mod),mod-2));
		memset(dp,0,sizeof(dp));
		dp[0]=1;
		for(int j=1;j<=k+2;j++){
			if(i==j) continue;
			for(int t=k+1;t>=0;t--){
				if(t) dp[t]=(1ll*dp[t]*(mod-j)+dp[t-1])%mod;
				else dp[t]=1ll*dp[t]*(mod-j)%mod;
			}
		}
		for(int j=0;j<=k+1;j++) _Add(c[j],1ll*dp[j]*tmp);
	}
}
int calc1(ll n){
	n%=mod;
	return n*(n+1)%mod*inv2%mod;
}
map<pli,int> mem;
int calc2(ll n,int k){
	if(mem.count(mkpr(n,k))) return mem[mkpr(n,k)];
	int ans=0,r=n%mod;
	for(int i=0,tmp=1;i<=k+1;i++){
		_Add(ans,1ll*cc[k][i]*tmp);
		tmp=1ll*tmp*r%mod;
	}
	return mem[mkpr(n,k)]=ans;
}
vector<ll> pw[W];
ll get(int j,ll m,ll n){
	if(!j) return m;
	if(j==1) return min(n,m);
	if(j==2) return min((ll)floor(sqrt(n*1.0)),m);
	int l=2,r=min(m,(ll)pw[j].size()-1),ans=2;
	while(l<=r){
		int mid=(l+r)>>1;
		if(pw[j][mid]<=n) ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
ll l,r,n;
int solve(ll m,ll n){
	if(m<=1) return 0;
	int h=log2((n<<1)-1),ans=0;
	for(int j=1;j<=h;j++) Add(ans,calc1(get(j-1,m,n)-1));
	ans=Mul(ans,n%mod);
	for(int j=1;j<=h;j++){
		ll x=get(j-1,m,n);
		Del(ans,calc2(x,j));
	}
	return ans;
}
void Init(){
	coe[0][1]=1;
	for(int i=1;i<=61;i++) lagrange(i,coe[i]),pw[i].push_back(0);
	for(int i=1;i<=1000000;i++){
		__int128 c=1;
		for(int j=1;j<=61;j++){
			c*=i;
			if(c>(ll)(1e18)) break;
			pw[j].push_back(c);
		}
	}
	for(int i=1;i<=61;i++){
		for(int j=0;j<=i+1;j++){
			cc[i][j]=coe[i][j]-coe[i-1][j];
		}
	}
}
void Clear(){}
void Mymain(){
	Clear();
	l=read(),r=read(),n=read();
	cout<<(solve(r,n)-solve(l-1,n)+mod)%mod<<'\n';
}
bool Mem2;
signed main(){
	#ifdef LOCAL
	assert(freopen("data.in","r",stdin));
	assert(freopen("test.out","w",stdout));
	#endif
	cin.tie(0),cout.tie(0);
	Init();int _=read();
	while(_--) Mymain();
	cerr<<"Time: "<<1000.0*clock()/CLOCKS_PER_SEC<<" ms\n";
	cerr<<"Memory: "<<(&Mem1-&Mem2)/1024.0/1024.0<<" MB\n";
	return 0;
}
```
