显然考虑原数列的差分数组，限制变为序列的和不超过 $n$，并且除第一天外其它天数的值处于 $[1,m]$。朴素的做法是容斥，但显然无法通过。

观察题目发现 $m(k-1)<n$。设第一天的值为 $v$，则当 $v+m(k-1)\le n$ 时后面的 $k-1$ 天可以任意摆放。

设 $t=n-m(k-1)$，则我们先计算出当第一天的值取在 $[1,t)$ 时的答案。接下来我们设将 $n$ 个数分在 $k-1$ 天中，且每一天的数都在 $[1,m]$ 中的方案数为 $S(n)$。为了方便，我们定义，对于 $n>m(k-1)$ 或 $n<0$ 有 $S(n)=0$。

枚举除第一天外所有天的值之和，答案即为 $\sum\limits_{i=0}^n S(i)(n-i)$（注意：$n>m(k-1)$，所以上界取到 $n$ 是合法的）。计算似乎仍然困难，但我们有两个等式成立：

1. $\sum\limits_{i=0}^n S(i)=m^{k-1}$。

2. $S(i)=S((m+1)(k-1)-i)$。

对于等式 $1$，$m^{k-1}$ 和 $\sum\limits_{i=0}^{m(k-1)}S(i)$ 都涵盖了每一种划分方案，自然相等。对于等式 $2$，设一天分配的数为 $x$，令其变为 $m-x+1$，不难发现仍然满足限制，且新的和为 $(m+1)(k-1)-i$。

于是可以计算上式：

$$\begin{aligned}\sum_{i=0}^nS(i)(n-i)&= \frac {1}{2} \left(\sum_{i=0}^{n}S(i)(n-i)+\sum_{i=0}^nS((m+1)(k-1)-i)(n-i)\right)\\ &= \frac 12\left(\sum_{i=0}^n S(i)(n-i)+\sum_{i=0}^nS(i)(n+i-(m+1)(k-1)) \right )\\&= \frac 12 \sum_{i=0}^nS(i)(2n-(m+1)(k-1)) \\&= \frac {(2n-(m+1)(k-1))m^{k-1}}2\end{aligned}$$

再加上一开始的答案即可。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll; 
ll n, k, m; int mod; 

ll qpow (ll x, ll y) {
	ll res = 1;
	while (y) {
		if (y&1) res = res*x%mod;
		x = x*x%mod; y >>= 1; 
	}
	return res; 
}

int main () {
	cin >> n >> k >> m >> mod; 
	ll t = m*(k-1), ans; 
	if (m&1) ans = (n-t+(t-k+1)/2)%mod*qpow(m, k-1)%mod;
	else ans = (n-t)%mod*qpow(m, k-1)%mod+(t-k+1)%mod*(qpow(m, k-2)*(m/2)%mod)%mod; 
	ans %= mod; if (ans < 0) ans += mod; 
	cout << ans;  
	return 0; 
}
```
