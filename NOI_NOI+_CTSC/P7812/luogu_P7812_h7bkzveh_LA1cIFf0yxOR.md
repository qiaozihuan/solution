这题太不牛了把。

首先一眼退火，直接开写。

既然要退火就要退的大一些，自然计算就要快一点。

每次只交换两个数，可以直接计算它们造成的影响。

之后直接退退退，$d=1-10^{-7},T_0=10^{15},T_e=10^{-6}$，直接过 #1#2#4#5#6#7#8#9#10.

\#3 过不去怎么办？退退退！

$d=1-10^{-8},T_e=10^{-2}$，多跑几次就过了。

事实上做了三个小时，中间有不少时间在调两个弱智问题（一个是 @FelderQwQ 把 #7 限制当成 149 开头然后做了半天做不出来，另一个是 $\frac{cur-lst}t$ 打成了 $\frac{|cur-lst|}t$ 导致挂飞），我很好奇为啥有那么多人模拟退火都过不去。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<int,ll> pil;
#define fi first
#define se second
#define endl '\n'
#define mp make_pair
#define pb push_back
#define all(x) x.begin(),x.end()
#define Cl(x) memset(x,0,sizeof(x))
const bool DC=0;
const ll mod=0;
const int N=0;
ll gcd(ll a,ll b){return b?gcd(b,a%b):a;}
ll qpow(ll a,ll b,ll p=mod){ll ans=1;for(;b;b>>=1,a=a*a%p)if(b&1)ans=ans*a%p;return ans;}
void NO(){cout<<"NO\n";}
void YES(){cout<<"YES\n";}
mt19937 rnd((unsigned long long)new char);
int rnad(){return abs((int)rnd());}
int rd(int l,int r){return rnad()%(r-l+1)+l;}

int n;
ll a[1005];
ll p[1005],r[1005],as[1005];
ll ans;
double d=0.99999999,eps=1e-2;
ll calc(int x,ll v,ll _){// 这里参考了 chenxia25 大神的写法
	ll A=p[x>2?x-2:x+n-2],B=p[x>1?x-1:n],&C=p[x],D=p[x<n?x+1:1],E=p[x<n-1?x+2:x+2-n];
	_-=(a[A]*a[B]*B+a[B]*C*a[D]+D*a[D]*a[E])*a[C];
	C=v;
	_+=(a[A]*a[B]*B+a[B]*C*a[D]+D*a[D]*a[E])*a[C];
	return _;
}
void upd(ll tmp){if(tmp>ans)ans=tmp,memcpy(as,p,sizeof(p));}
void sa(double t,bool st){
	ll lst=ans;
	ll cnt=0;
	if(st)for(int i=1;i<=n;i++)lst=ans=calc(i,i,lst);
	while(t>eps){
		int x=rd(1,n),y=rd(1,n),px=p[x],py=p[y];
		ll cur=calc(y,px,lst);
		cur=calc(x,py,cur);
		upd(cur);
		if(++cnt%1000000==0)cerr<<"cnt: "<<cnt<<", cur: "<<cur<<", ans: "<<ans<<", t: "<<t<<", "<<x<<" "<<y<<" "<<px<<" "<<py<<"\n";
		if(exp((cur-lst)/t)>rd(0,32767)/32767.0)lst=cur;
		else swap(p[x],p[y]);
		t*=d;
	}
}

void __INIT__(){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);}
void __SOLVE__(int _case){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	sa(1e15,1);cerr<<"ans: "<<ans<<"\n";
	cerr<<"total ans: "<<ans<<"\n";
	for(int i=1;i<=n;i++)cout<<as[i]<<" \n"[i==n];
}
int main(){/*freopen(".in","r",stdin);freopen(".out","w",stdout);*/__INIT__();int T;DC?cin>>T,1:T=1;for(int _CASE=1;_CASE<=T;_CASE++)__SOLVE__(_CASE);return 0;}

```
