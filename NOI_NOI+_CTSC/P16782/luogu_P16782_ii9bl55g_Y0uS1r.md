不难发现，本质是在求 $(1+x+x^2+\cdots +x^m)^{n-1}$ 的**各次项**系数，要求 $\mathcal O(nm)$。为了方便叙述，我们就求 $(1+x+x^2+\cdots +x^m)^n$ 的各次项系数。

很显然，我们用 $\mathcal O(nm\log{nm})$ 的 NTT 可以很容易地解决这道题，但是 NTT 常数很大，明显过不了。

令 $f(x)=(1+x+x^2+\cdots +x^m)^n$。对其**求导**：$$f'(x)=n(1+x+x^2+\cdots +x^n)^{n-1}(1+2x+\cdots mx^{m-1})$$

为了让右边出现 $f(x)$，同乘 $(1+x+x^2+\cdots +x^m)$：
$$ (1+x+x^2+\cdots +x^m)f'(x)=nf(x)(1+2x+\cdots +mx^{m-1})$$

显然，如果 $f(x)=\sum a_ix^i$，则 $f'(x)=\sum ia_ix^{i-1}$，那么，我们研究等式两边的 $x^{k-1}$ 次项系数：
$$\sum\limits_{j=0}^m (k-j)a_{k-j}=n\sum\limits_{j=1}^m ja_{k-j}$$

提出 $a_k$：
$$\begin{aligned} a_k&=\frac{1}{k}(n\sum\limits_{j=1}^m ja_{k-j}-\sum\limits_{j=1}^m(k-j)a_{k-j})\\ &=\frac{n+1}{k}\sum\limits_{j=1}^m ja_{k-j}-\sum\limits_{j=1}^m a_{k-j}\end{aligned}$$

尝试滑动窗口，设 $T_k=\sum\limits_{j=1}^m ja_{k-j},S_k=\sum\limits_{j=1}^m a_{k-j}$。则当 $k\rightarrow k+1$ 时，$S_{k+1}=S_{k}-a_{k-m},T_{k+1}=T_k+S_{k+1}-ma_{k-m}$。这样我们就能够滑动窗口了。时间复杂度 $\mathcal O(nm)$。

注意需要线性预处理逆元。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int p = 998244353; const int N = 1e6 + 5; typedef long long ll;
int n, m, a[N], tot; ll fac[N], invfac[N], inv[N], x[N];
ll qpow(ll a, ll b) { ll ret = 1; for(; b; b >>= 1, a = a * a % p) if(b&1) ret = ret * a % p; return ret; }
void init() {
	fac[0] = 1; tot = n * m;
	for(int i = 1; i <= tot; i++) fac[i] = fac[i-1] * i % p;
	invfac[tot] = qpow(fac[tot], p - 2);
	for(int i = tot - 1; i >= 0; i--) invfac[i] = invfac[i+1] * (i + 1) % p;
	for(int i = 1; i <= tot; i++) inv[i] = invfac[i] * fac[i-1] % p;
}
int main() {
	scanf("%d%d", &n, &m); for(int i = 0; i <= m * (n - 1); i++) scanf("%d", &a[i]);
	init(); x[0] = 1; ll ans = x[0] * a[0] % p, s = 1, t = 1;
	for(int i = 1; i <= m * (n - 1); i++) {
		x[i] = (n * inv[i] % p * t % p - s) % p;
		(ans += x[i] * a[i] % p) %= p;
		(s += x[i]); if(i >= m) (s -= x[i-m]) %= p;
		(t += s) %= p; if(i >= m) (t -= m * x[i-m] % p) %= p;
	}
	printf("%lld\n", (ans + p) % p);
	return 0;
}
```
