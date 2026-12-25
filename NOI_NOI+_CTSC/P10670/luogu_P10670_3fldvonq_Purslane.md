# Solution

什么魔怔题 /oh

根据高斯函数的性质，你可以将 $x$ 下取整，不妨设 $x \in \mathbb N$。

----------

显然有 $\lfloor \dfrac{nk+x}{m} \rfloor = \dfrac{(nk+x) - (nk+x) \bmod m}{m}$，将两部分分开计算。

前一部分是容易的，枚举 $m$，则：
$$
\sum_{n=1}^N \sum_{k=0}^{m-1} nk+x = Nmx + (\sum_{n=1}^N n)(\sum_{k=0}^{m-1} k)
$$
两个等差数列求和即可。

----------

考虑 $(nk+x) \bmod m$ 有什么规律。发现 $n$ 也固定后，$k$ 构成了模 $m$ 的完系。

$nk$ 呢？设 $g = \gcd(n,m)$，那么 $nk \bmod m$ 完全遍历了 $0$，$g$，$2g$，$\cdots$，$m-g$ 恰好 $g$ 次。

让 $x$ 对 $g$ 取模，则 $(nk+x) \bmod m$ 完全遍历了 $x$，$g+x$，$2g+x$，$\cdots$，$m-g+x$ 恰好 $g$ 次。

$x$ 在里面的贡献是 $mx$，除掉 $m$ 后恰好为 $x$。

$g$ 在里面的贡献是 $g \times (0+m-g) \times \dfrac{m}{2g}$，除掉 $m$ 后为 $\dfrac{m-g}{2}$。

所以，我们愉快的求出 
$$
\sum_{k=0}^{m-1} \dfrac{(nk+x) \bmod m}{m} = x \bmod \gcd(n,m) + \dfrac{m - \gcd(n,m)}{2}
$$
问题变为求
$$
\sum_{n=1}^N \sum_{m=1}^M x \bmod \gcd(n,m) + \dfrac{m - \gcd(n,m)}{2}
$$
我们只需要对每个 $d$ 求出
$$
\sum_{n=1}^N \sum_{m=1}^M [\gcd(n,m) = d]
$$
也就是
$$
\sum_{n=1}^{\lfloor \frac{N}{d} \rfloor} \sum_{m=1}^{\lfloor \frac{M}{d} \rfloor} [\gcd(n,m) = 1]
$$
对 $d$ 用整除分块（其实不用整除分块，你可以写一个记忆化），再在这个经典问题里面用莫反即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10,MOD=998244353,_2=(MOD+1)/2;
int N,M,x,ans,cnt[MAXN];
int sum(int l,int r) {return (r-l+1)*(l+r)/2%MOD;}
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int flg[MAXN],mu[MAXN];
void init(int mx) {
	vector<int> pr;
	mu[1]=1;
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i),mu[i]=-1;
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) break ;
			mu[i*v]=-mu[i];	
		}
	}
	ffor(i,2,mx) mu[i]+=mu[i-1];
	return ;
}
map<pair<int,int>,int> sans;
int calc(int n,int m) {
	if(sans.count({n,m})) return sans[{n,m}];
	int tans=0;
	int l=1,r;
	while(l<=min(n,m)) {
		int r=min(n/(n/l),m/(m/l));
		tans+=(mu[r]-mu[l-1])*(n/l)%MOD*(m/l)%MOD;
		l=r+1;
	}
	int psl=0;
	ffor(i,1,n) ffor(j,1,m) psl+=(__gcd(i,j)==1);
	assert(psl==tans);
	return sans[{n,m}]=tans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>N>>M>>x,init(500000);
	ffor(m,1,M) ans=(ans+N*x%MOD+qpow(m,MOD-2)*sum(1,N)%MOD*sum(0,m-1))%MOD;	
	ffor(d,1,min(N,M)) cnt[d]=calc(N/d,M/d),ans=(ans-(x%d)*cnt[d])%MOD;
	ffor(d,1,min(N,M)) ans=(ans+_2*d%MOD*cnt[d])%MOD;
	ffor(m,1,M) ans=(ans-_2*m%MOD*N)%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
