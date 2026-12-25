# Solution

显然大多数 $(i,j)$ 都是无用的。$\mu(ij) \neq 0$ 的一个必要条件是 $\gcd(i,j) = 1$。而此时 $\mu(ij) = \mu(i) \mu(j)$。因此转化为：

$$
\sum_{i=1}^n \sum_{j=1}^n [\gcd(i,j) =1] (i \mu(i))(j \mu(j))
$$

考虑钦定 $i\le j$（大多 $i=j$ 的情况都是没用的）。发现这就是：

$$
n \mu(n) \sum_{i=1}^n [\gcd(i,n) = 1] i \mu(i)
$$

后者套一层莫反就是：

$$
\sum_{d \mid n} \mu(d) \sum_{d \mid i} i \mu(i)
$$

我们从小到大加入每一个 $n$。将 $n \mu(n)$ 加到所有 $d \mid n$ 上。查询也是类似的。

所以总复杂度为 $O(n \log n)$，足已通过本题。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,MOD=998244353;
int T,n,mu[MAXN],sum[MAXN],ans[MAXN],flg[MAXN];
vector<int> frac[MAXN];
void init(int mx) {
	mu[1]=1;
	vector<int> pr;
	ffor(i,2,mx) {
		if(!flg[i]) mu[i]=-1,pr.push_back(i);
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) break ;
			mu[i*v]=-mu[i];	
		}
	}
	ffor(i,1,mx) if(mu[i]) ffor(j,1,mx/i) frac[i*j].push_back(i);
	ffor(i,1,mx) {
		for(auto d:frac[i]) sum[d]=(sum[d]+mu[d]*mu[i]*i)%MOD;
		for(auto d:frac[i]) ans[i]=(ans[i]+sum[d])%MOD;
		ans[i]=1ll*ans[i]*i*mu[i]%MOD;
	}
	ans[1]=1;
	ffor(i,2,mx) ans[i]=(ans[i-1]+2ll*ans[i])%MOD;
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	init(1000000);
	while(T--) {
		int n;
		cin>>n;
		cout<<(ans[n]%MOD+MOD)%MOD<<'\n';	
	}
	return 0;
}
```
