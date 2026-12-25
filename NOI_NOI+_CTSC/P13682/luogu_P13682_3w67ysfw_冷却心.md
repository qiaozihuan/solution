式子题，依托。

先记两个前缀和。$b_i=\sum_{j=1}^ia_j$，$s_i=\sum_{j=1}^ib_j$。前置知识包含几个常用的组合数公式，范德蒙德卷积。

考虑枚举每个区间的贡献，为区间平均数乘以每种隔开这个区间的方案的划分段数的倒数之和，最后把答案除以插板方案数 $2^{n-1}$。

注意到开头和结尾的区间只需要一边插板，其他区间左右都需要隔开，所以先讨论这种情况。以开头为例，设极长连通区间为 $[1,d]$，枚举总分段数 $c$，那么还需要在右侧的 $n-d$ 个位置之间分成 $c-1$ 段，方案数 $\binom{n-d-1}{c-2}$，所以该区间的贡献是：

```math
\frac{b_d}{d}\sum_{c=2}^{n-d+1}\frac{1}{c}\binom{n-d-1}{c-2}.
```

记右边这个求和式子为 $f(n-d)$，发现有个 $1/c$ 在里面很赤石，于是考虑把它塞进组合数里面：

```math
\begin{aligned}
f(n)&=\sum_{i=2}^{n+1}\frac{1}{i}\binom{n-1}{i-2}=\left(\sum_{i=2}^{n+1}\binom{n+1}{i}(i-1)\right) / (n(n+1)),\\n(n+1) f(n)&=\sum_{i=2}^{n+1}(i-1)\binom{n+1}{i}\\&=1+\sum_{i=0}^{n+1}i\binom{n+1}{i}-\sum_{i=0}^{n+1}\binom{n+1}{i}\\&=1+(n+1)2^n-2^{n+1}.
\end{aligned}
```

预处理逆元和 $2$ 的幂次之后就可以 $\mathcal O(1)$ 计算 $f(n-d)$，从而 $\mathcal O(n)$ 求出开头结尾区间的贡献。快速幂带老哥会被卡常。

然后考虑平凡区间。对于一个极大的连通区间 $[l,r]$，平均数为 $(b_r-b_{l-1})/(r-l+1)$，枚举总划分段数 $c$，然后枚举在左侧划分了 $t$ 段，右侧划分了 $c-t-1$ 段，插板方案数 $\binom{l-2}{t-1}\binom{n-r-1}{c-t-2}$，该区间的贡献为：

```math
\frac{b_r-b_{l-1}}{r-l+1}\sum_{c=3}^{n-r+l}\frac{1}{c}\sum_{t=1}^{c-2}\binom{l-2}{t-1}\binom{n-r-1}{c-t-2}.
```

后面的组合数乘积求和用范德蒙德卷积卷起来得到 $\sum (1/c)\binom{n-r+l-3}{c-3}$，发现它只和区间长度有关，于是枚举区间长度 $d$，改写上式：

```math
\sum_{d=1}^{n-2}\frac{S(d)}{d}\sum_{c=3}^{n-d+1}\frac{1}{c}\binom{n-d-2}{c-3}.
```

其中 $S(d)$ 为长度为 $d$ 的非开头结尾区间的总和，可以用前缀和的前缀和 $s$ 简单计算，$S(d)=s_{n-1}-s_d-s_{n-d-1}$。记后面这一坨组合数求和为 $g(n-d)$。里面带个 $1/c$，处理方式类似：

```math
\begin{aligned}
g(n)&=\sum_{i=3}^{n+1}\frac{1}{c}\binom{n-2}{c-3}\\&=\left(\sum_{i=3}^{n+1}\binom{n+1}{i}(i-1)(i-2)\right)/(n(n-1)(n+1)),\\
n(n-1)(n+1)g(n)&=\sum_{i=3}^{n+1}\binom{n+1}{i}(i^2-3i+2)\\&=-2+\sum_{i=0}^{n+1}i^2\binom{n+1}{i}-3\sum_{i=0}^{n+1}i\binom{n+1}{i}+2\sum_{i=0}^{n+1}\binom{n+1}{i}\\&=-2+(n+1)(n+2)2^{n-1}-3(n+1)2^n+2^{n+2}.
\end{aligned}
```

于是可以 $\mathcal O(1)$ 计算 $g(n)$，$\mathcal O(n)$ 求出平凡区间贡献，然后两种贡献加一起除以总方案数得到答案。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 1e6 + 10;
const ull MOD = 998244353;
ull Qpow(ull x, ull k, ull P) {
	ull ret = 1, tmp = (x + P) % P;
	while (k) {
		if (k & 1) ret = ret * tmp % P;
		tmp = tmp * tmp % P; k >>= 1;
	} return ret;
}
int n; ull A[N], S[N], pw[N], inv[N];
int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n; pw[0] = inv[1] = 1;
	for (int i = 1; i <= n + 1; i ++) pw[i] = pw[i - 1] * 2 % MOD;
	for (int i = 2; i <= n + 1; i ++) inv[i] = (MOD - inv[MOD % i] * (MOD / i) % MOD) % MOD;
	for (int i = 1; i <= n; i ++) 
		cin >> A[i], A[i] = (A[i] + A[i - 1]) % MOD, S[i] = (S[i - 1] + A[i]) % MOD;
	ull Ans = A[n] * Qpow(n, MOD - 2, MOD) % MOD;
	for (int d = 1; d < n; d ++) {
		ull res = 1, t = n - d;
		res = (res + (t + 1) * pw[t] % MOD + MOD - pw[t + 1]) % MOD;
		res = res * inv[t] % MOD * inv[t + 1] % MOD;
		Ans = (Ans + res * (A[d] + A[n] + MOD - A[n - d]) % MOD * inv[d]) % MOD;
	} 
	for (int d = 1; d <= n - 2; d ++) {
		ull res = 0, t = n - d;
		res = (MOD - 2 + (t + 1) * (t + 2) % MOD * pw[t - 1] % MOD + pw[t + 2] % MOD) % MOD;
		res = (res + MOD - 3 * (t + 1) * pw[t] % MOD) % MOD;
		res = res * inv[t] % MOD * inv[t + 1] % MOD * inv[t - 1] % MOD % MOD;
		ull sum = ((S[n - 1] + MOD - S[d]) + MOD - S[n - d - 1]) % MOD; 
		Ans = (Ans + res * sum % MOD * inv[d]) % MOD;
	} cout << Ans * Qpow(pw[n - 1], MOD - 2, MOD) % MOD << "\n";
	return 0;
}
```
