由题意得 $ab-ac-bc=0$。

两边同时加 $c^2$ 得 $(a-c)(b-c)=c^2$。很难不证明此时 $(a-c, b-c)=1$，设 $a-c = p^2,b-c = q^2$，则一对 $(p,q)$ 能对答案产生贡献当且仅当 $(p,q)=1,pq+\max^2(p,q)\leq n$。很难不观察到 $p=q$ 的答案仅有 $(2,2,1)$ 一组，所以很难求不出 $p>q$ 的答案再 $\times 2+1$。

$\sum_{p=1}^n\sum_{q=1}^{\min(p-1,n\div p-p)}[(p,q)=1]$。

考虑莫反，很难不求出答案为 $\sum_{d=1}^n\mu(d)\sum_{i=1}^{n\div d}\max(0,\min(di-1,\dfrac n{di}-di))$。

很难不发现后面式子中含有 $d$ 不能数论分块，但很难不发现对于答案有贡献的 $i,d\leq \sqrt n$。所以枚举 $\sqrt n$ 内的 $i,d$ 即可做到复杂度 $O(\sqrt n\log\sqrt n)$。

```cpp
// Problem: P4844 LJJ爱数数
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P4844
// Memory Limit: 250 MB
// Time Limit: 1000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N = 1e6 + 10;
ll n;
int mu[N], p[N], c, v[N];

int main(){
	n = 1e6;
	mu[1] = 1;
	for(int i = 2; i <= n; ++ i){
		if(!v[i]){
			p[++c] = i;
			mu[i] = -1;
		}
		for(int j = 1; j <= c && i * p[j] <= n; ++ j){
			v[i*p[j]] = 1;
			if(i % p[j]){
				mu[i*p[j]] = -mu[i];
			} else {
				mu[i*p[j]] = 0;
				break;
			}
		}
	}
	cin >> n;
	ll m = sqrt(n);
	ll ans = 0;
	for(ll d = 1; d <= m; ++ d){
		ll tmp = 0;
		for(ll i = 1; i <= m/d; ++ i){
			tmp += min(i-1, n/i/d/d-i);
		}
		ans += tmp * mu[d];
	}
	cout << ans * 2 + 1;
	return 0;
}
```
