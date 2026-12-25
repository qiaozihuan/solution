考完连夜恶补杜教筛（

## 思路
我第一眼看上去就想起了这题：[P2158 [SDOI2008] 仪仗队](https://www.luogu.com.cn/problem/P2158)。

我们不难发现：如果某条直线穿过了若干个点，那么它第一个穿过的点 $(x,y)$ 一定满足 $\gcd(x,y)=1$。

证明：

假设 $\gcd(x,y)=d(d>1)$，则 $(\frac{x}{d},\frac{y}{d})$ 一定也被该直线穿过，且比 $(x,y)$ 先被穿过。

而且，每一个 $\gcd(x,y)=1$ 的点都唯一对应一条直线。所以，我们可以枚举 $\gcd(x,y)=1$ 的点，并考虑它的贡献。易知这条直线上共有 $\lfloor\frac{n}{\max\{x,y\}}\rfloor$ 个点。所以，我们写出答案的表达式：

$$\sum_{x=1}^n\sum_{y=1}^n[\gcd(x,y)=1]\times\lfloor\frac{n}{\max\{x,y\}}\rfloor^2$$

考虑化简。注意到那个 $\max$ 不好处理，我们不妨先讨论 $x\ge y$ 的情况。$x\le y$ 的情况是对称的，最后减去 $x=y$ 的重复情况即可。

则在 $x\ge y$ 时，答案为：

$$
\begin{aligned}
&\sum_{x=1}^n\sum_{y=1}^x[\gcd(x,y)=1]\times\lfloor\frac{n}{x}\rfloor^2\\
&=\sum_{x=1}^n\lfloor\frac{n}{x}\rfloor^2\sum_{y=1}^x[\gcd(x,y)=1]\\
&=\sum_{x=1}^n\lfloor\frac{n}{x}\rfloor^2\times\varphi(x)\\
\end{aligned}
$$

这样，前三个 Subtask 的部分分就到手了，可以 $O(n)$ 线性处理。

但是，最后一个 Subtask 就不能这么做了。怎么办呢？

注意到 $\lfloor\frac{n}{x}\rfloor^2$ 是一个整除式，可以使用数论分块优化计算。这样就只要枚举 $O(\sqrt n)$ 次了。但是，这样我们就需要求出 $\varphi(x)$ 的前缀和，可以使用杜教筛实现。

## 代码
```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 1e7 + 5, mod = 1e9 + 7;

int pr[maxn], ntp[maxn], ps = 0;
ll phi[maxn], n2;
map<int, ll> mp;

void prime(int m){
	ntp[1] = phi[1] = 1;
	for(int i = 2; i <= m; i ++){
		if(!ntp[i]) pr[++ ps] = i, phi[i] = i - 1;
		for(int j = 1; j <= ps && i * pr[j] <= m; j ++){
			ntp[i * pr[j]] = 1;
			if(i % pr[j] == 0){
				phi[i * pr[j]] = phi[i] * pr[j];
				break;
			}else phi[i * pr[j]] = phi[i] * phi[pr[j]];
		}
	}
}
ll sum(ll m){
	if(m <= n2) return phi[m];
	if(mp[m]) return mp[m];
	ll l = 2, r;
	ll ans = 0;
	while(l <= m){
		r = m / (m / l);
		ans = (ans + sum(m / r) * (r - l + 1) % mod) % mod;
		l = r + 1;
	}
	ans = ((m * (m + 1) / 2) % mod + (mod - ans)) % mod;
	mp[m] = ans;
	return ans;
}

int main(){
	ll n;
	scanf("%lld", &n);
	n2 = powl(n, 2.0 / 3.0);
	prime(n2);
	for(int i = 1; i <= n2; i ++) phi[i] = (phi[i] + phi[i - 1]) % mod;
	ll ans = 0;
	ll l = 1, r;
	while(l <= n){
		r = n / (n / l);
		ans = (ans + ((n / r) * (n / r) % mod) * (sum(r) + mod - sum(l - 1)) % mod) % mod;
		l = r + 1;
	}
	ans = (ans * 2 % mod + (mod - n * n % mod)) % mod;
	printf("%lld", ans);
	return 0;
}
```
