先考虑 $n$ 固定的情况下 $x$ 位置的答案 $f_x$。

不妨假设答案的转移路径是 $1=a_0\rightarrow a_1\rightarrow a_2\rightarrow\cdots\rightarrow a_m=x$，则答案为 $1+\sum_{i=1}^{m}(\lfloor \frac{n}{a_{i-1}}\rfloor - \frac{a_i}{a_{i-1}}+1)$。盯着这个式子会发现让转移次数变多显然不劣，并且我们优先转移较大的质因子。

现在我们对 $n$ 做扫描线，每次 $n$ 增大时暴力算出 $f_n$ 同时记录 $\lfloor \frac{n}{i}\rfloor$ 的出现次数 $c_i$，对每个 $x|n$ 将答案累加 $c_x$。

这样暴力做的话复杂度是 $O(T\log T+n\log n)$ 的，但我们要记录每个数的因子，空间复杂度无法承受，且常数极大。

考虑优化。只存储满足 $x^2\le n$ 的 $x|n$，并对 $\le B=10$ 的因子单独处理，这样只用存储 $<1\times 10^7$ 个数，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
constexpr ll N=2000007,B=10;
ll ans[N],now;
int T,n=2000000,cnt[N],p[N],prime[N],nP,ok[N];
vector<int> q[N],d[N];
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	p[1]=1;
	for (int i=2;i<=n;++i){
		if (!ok[i]){prime[++nP]=p[i]=i;}
		for (int j=1;i*prime[j]<=n;++j){
			ok[i*prime[j]]=1;p[i*prime[j]]=p[i];
			if (i%prime[j]==0) break;
		}
	}
	for (int i=B+1;i*i<=n;++i) for (ll j=i*i;j<=n;j+=i) d[j].emplace_back(i);
	cin>>T;
	for (int x,i=1;i<=T;++i){cin>>x;q[x].emplace_back(i);}
	for (int i=now=1;i<=n;++i){
		for (int x=2;x<=B&&x*x<=i;++x) if (i%x==0){
			now+=cnt[x];
			if (x*x!=i) now+=cnt[i/x];
		}
		for (auto x:d[i]){
			now+=cnt[x];
			if (x*x!=i) now+=cnt[i/x];
		}
		now+=i-1;
		int x=i;
		while(x!=1){
			now-=p[x]-1;x/=p[x];
			now+=i/x;++cnt[x];
		}
		for (auto x:q[i]) ans[x]=now;
	}
	for (int i=1;i<=T;++i) cout<<ans[i]<<'\n';
	return 0;
}
```
