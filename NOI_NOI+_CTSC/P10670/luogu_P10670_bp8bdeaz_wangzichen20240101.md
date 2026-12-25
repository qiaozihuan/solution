记内层和为

$$
S(n,m)=\sum_{k=0}^{m-1}\left\lfloor \frac{nk+x}{m}\right\rfloor
$$

令 $n=qm+r$，其中 $0\le r<m$，$q=\lfloor n/m\rfloor$，$g=\gcd(n,m)$。可以证明：

$$
S(n,m)=\frac{nm-n-m+g}{2}+g\left\lfloor \frac{x}{g}\right\rfloor
$$

于是总答案为

$$
Ans=\frac12\sum_{n,m}(nm-n-m)
+\frac12\sum_{n,m}\gcd(n,m)
+\sum_{n,m}\gcd(n,m)\left\lfloor \frac{x}{\gcd(n,m)}\right\rfloor
$$

记 $L=\min(N,M)$。

直接等差数列求和：

$$
\sum_{n=1}^N\sum_{m=1}^M(nm-n-m)
=\left(\sum_{n=1}^N n\right)\left(\sum_{m=1}^M m\right)
-M\sum_{n=1}^N n
-N\sum_{m=1}^M m
$$

利用欧拉函数：

$$
\sum_{n=1}^N\sum_{m=1}^M\gcd(n,m)
=\sum_{d=1}^L \varphi(d)\left\lfloor \frac Nd\right\rfloor\left\lfloor \frac Md\right\rfloor
$$

设

$$
f(d)=d\left\lfloor \frac{x}{d}\right\rfloor
$$

用莫比乌斯反演：

$$
\sum_{n,m}f(\gcd(n,m))
=\sum_{t=1}^L \left\lfloor \frac Nt\right\rfloor\left\lfloor \frac Mt\right\rfloor h(t)
$$

其中

$$
h(t)=\sum_{d\mid t}f(d)\,\mu(t/d)
$$

线性筛预处理 $\mu,\varphi$，枚举倍数计算 $h(t)$，时间复杂度为 $O\big((N+M)\log L\big)$。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int inv2 = 499122177;
const int S = 100000000LL;
const int N = 5e5 + 10;
int u[N],f[N],r[N],h[N];
bool w[N];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int n,m;
	string t;
	cin >> n >> m >> t;
	int x = 0;
	size_t q = t.find('.');
	if(q == string::npos){
		x = stoll(t) * S;
	}
	else{
		string a = t.substr(0,q);
		string b = t.substr(q + 1);
		if(a.empty()) a = "0";
		if(b.size() > 8) b = b.substr(0,8);
		while(b.size() < 8) b.push_back('0');
		x = stoll(a) * S + stoll(b);
	}
	int l = min(n,m);
	u[1] = 1;
	f[1] = 1;
	int c = 0;
	for(int i = 2;i <= l;++i){
		if(!w[i]){
			r[++c] = i;
			u[i] = -1;
			f[i] = i - 1;
		}
		for(int j = 1;j <= c;++j){
			int k = r[j];
			long long z = 1LL * i * k;
			if(z > l) break;
			w[z] = true;
			if(i % k == 0){
				u[z] = 0;
				f[z] = f[i] * k;
				break;
			}
			else{
				u[z] = -u[i];
				f[z] = f[i] * (k - 1);
			}
		}
	}
	int A = 1LL * (n % mod) * ((n + 1) % mod) % mod * inv2 % mod;
	int B = 1LL * (m % mod) * ((m + 1) % mod) % mod * inv2 % mod;
	int C = A * B % mod;
	int D = (C - (m % mod) * A % mod - (n % mod) * B % mod) % mod;
	D = (D % mod + mod) % mod;
	D = D * inv2 % mod;
	int E = 0;
	for(int i = 1;i <= l;++i){
		int g = 1LL * (n / i) * (m / i) % mod;
		E = (E + g * f[i]) % mod;
	}
	for(int i = 0;i <= l;++i) h[i] = 0;
	for(int i = 1;i <= l;++i){
		long long d = 1LL * i * S;
		long long c2 = x / d;
		if(c2 == 0) continue;
		int e = 1LL * i * c2 % mod;
		if(e == 0) continue;
		for(int j = 1;i * j <= l;++j){
			int k = u[j];
			if(k == 0) continue;
			int t = i * j;
			if(k == 1){
				h[t] += e;
				if(h[t] >= mod) h[t] -= mod;
			}
			else{
				h[t] -= e;
				if(h[t] < 0) h[t] += mod;
			}
		}
	}
	int F = 0;
	for(int i = 1;i <= l;++i){
		int g = 1LL * (n / i) * (m / i) % mod;
		F = (F + g * h[i]) % mod;
	}
	int z = (D + E * inv2 % mod + F) % mod;
	z = (z % mod + mod) % mod;
	cout << z;
	return 0;
}
```
