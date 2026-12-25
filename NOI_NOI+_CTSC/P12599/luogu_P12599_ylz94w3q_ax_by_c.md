加训数学，你什么时候能学学一题想两个小时的 zky 呢？

题意：求 $\sum_{i=1}^{n}\sum_{j=1}^{n}\mu(ij)ij$。

注意到 $[\mu(ij)\neq 0]=[\gcd(i,j)=1]$。

$=\sum_{i=1}^{n}\sum_{j=1}^{n}[\gcd(i,j)=1]\mu(ij)ij$。

莫反，同时两数互质的时候可以直接拆开。

$=\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{d\mid i,d\mid j}\mu(d)\mu(i)\mu(j)ij$。

变换求和顺序。

$=\sum_d\mu(d)(\sum_{d\mid i}\mu(i)i)^2$。

考虑直接递推，对于每个 $i$ 会有 $d(i)$ 次变化，总复杂度 $O(T+n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const ll mod=998244353;
const int N=1e6+5;
int mu[N];
vector<int>ds[N];
ll ans[N],s[N],cur;
void Init(int n){
	mu[1]=1;
	rep(i,1,n){
		for(int j=i;j<=n;j+=i)ds[j].pb(i);
		for(int j=i*2;j<=n;j+=i)mu[j]-=mu[i];
	}
	rep(i,1,n){
		for(auto d:ds[i]){
			cur=(cur-s[d]*s[d]%mod*mu[d]+mod)%mod;
			s[d]=(s[d]+i*mu[i]+mod)%mod;
			cur=(cur+s[d]*s[d]%mod*mu[d]+mod)%mod;
		}
		ans[i]=cur;
	}
}
void slv(int _csid,int _csi){
	Init(1000000);
	int q;
	scanf("%d",&q);
	rep(_,1,q){
		int x;
		scanf("%d",&x);
		printf("%lld\n",ans[x]);
	}
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=0;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```

感觉这题只要不把 $d$ 写成 $1\sim n$ 就赢了，但我是废物。
