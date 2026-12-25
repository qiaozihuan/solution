# Solution

一道平凡的题目。

考虑把所有数按照 $v(i)$ 分类。

注意到 $v(i) \le t$ 的数都是 $k$ 的倍数，其中 $k$ 是满足 $k \mid d$ 且 $d \mid k^t$ 的最小的  $k$。

所以我们计算

$$
\sum_{v(i) \le t} i^{t+1}
$$

本质在计算

$$
k^{t+1} \sum_{i=1}^{\lfloor \frac{n}{k} \rfloor} i^{t+1}
$$

这是拉格朗日插值的典中典用途。

不过考虑你可能多算了一些，所以这时候还要减去

$$
k^{t+2} \sum_{i=1}^{\lfloor \frac{n}{k} \rfloor} i^{t+2}
$$

注意特判 $d=1$。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100+10,MOD=998244353;
int T,n,d,D,mx;
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;	
	}
	return ans;
}
int sum_of_pow(int n,int k) {
	n%=MOD; int ans=0,pre=0;
	ffor(i,1,k+2) {
		pre=(pre+qpow(i,k))%MOD;
		int u=pre,d=1;
		ffor(j,1,k+2) if(i!=j) u=u*(n-j)%MOD,d=d*(i-j)%MOD;
		ans=(ans+u*qpow(d,MOD-2))%MOD;
	}
	return (ans%MOD+MOD)%MOD;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n>>d,mx=0,D=d;
		if(d==1) {cout<<sum_of_pow(n,2)<<'\n';continue ;}
		vector<pair<int,int>> frac;
		ffor(i,2,D/i) if(D%i==0) {
			int cnt=0;
			while(D%i==0) cnt++,D/=i;
			frac.push_back({i,cnt});
			mx=max(mx,cnt);
		}
		if(D!=1) frac.push_back({D,1}),mx=max(mx,1ll);
		int tans=sum_of_pow(n,1);
		roff(i,mx,1) {
			int mul=1; for(auto pr:frac) mul*=qpow(pr.first,pr.second/i+!!(pr.second%i));
			tans=(tans+qpow(mul,i+1)*sum_of_pow(n/mul,i+1))%MOD;
			if(i!=mx) tans=(tans-qpow(mul,i+2)*sum_of_pow(n/mul,i+2))%MOD;
			else tans=(tans-mul*sum_of_pow(n/mul,1))%MOD;
		}
		cout<<(tans%MOD+MOD)%MOD<<'\n';
	}
	return 0;
}
```
