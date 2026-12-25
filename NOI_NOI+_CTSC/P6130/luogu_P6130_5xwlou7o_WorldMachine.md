> 将长度为 $1$ 的线段随机分成 $n$ 段，第 $k$ 短的线段长度期望为：
> $$
> \dfrac 1n\sum_{i=n-k+1}^n\dfrac 1i
> $$

钦定最短的线段长度为 $X$，将所有的线段长度减去 $X$，就变成了在长度为 $1-nX$ 的线段上随机选点，因此有：
$$
P(X)=(1-nX)^{n-1}
$$
然后算期望。
$$
E(X_1)=\int_0^{\frac 1n}P(x)\text{d}x=\int_0^{\frac 1n}(1-nx)^{n-1}\text{d}x
$$
换元，令 $u=1-nx$。
$$
\int(1-nx)^{n-1}\text{d}x=-\dfrac 1n\int u^{n-1}\text{d}u=-\dfrac{u^n}{n(n-1)}=-\dfrac{(1-nx)^n}{n^2}
$$
代入定积分：
$$
E(X_1)=-\dfrac{(1-nx)^n}{n^2}\bigg|_0^\frac{1}{n}=0-(-\dfrac{1}{n^2})=\dfrac{1}{n^2}
$$
对于第 $k$ 短的情况，以 $k=2$ 为例，钦定最短线段长度为 $X$，将所有的线段长度减去 $X$，期望就是长度为 $1-nX$ 的线段上分 $n-1$ 段的最小值的期望，还要加上最短线段的期望，即：
$$
E(X_2)=\dfrac{1-nE(X_1)}{(n-1)^2}+E(X_1)=\dfrac{1-\frac 1n}{(n-1)^2}+\dfrac{1}{n^2}=\dfrac{1}{n(n-1)}+\dfrac{1}{n^2}=\dfrac 1n(\dfrac 1n+\dfrac 1{n-1})
$$
一般地，我们钦定前 $k-1$ 小的长度，即可得出第 $k$ 短的式子：
$$
E(X_k)=\dfrac{1-\sum_{i=1}^{k-1}(n-i+1)E(X_i)}{(n-k+1)^2}+E(X_{k-1})=\dfrac 1n\sum_{i=n-k+1}^n\dfrac 1i
$$
本题是这个结论的模板，预处理逆元和后缀和即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 10000005, p = 998244353;
int T, n, k, inv[N], sum[N], ans;
int main() {
	inv[1] = 1;
	for (int i = 2; i <= 1e7; i++) inv[i] = (ll)(p - p / i) * inv[p % i] % p;
	for (int i = 1e7; i >= 1; i--) sum[i] = (sum[i + 1] + inv[i]) % p;
	scanf("%d", &T);
	while (T--) {
		scanf("%d%d", &n, &k);
		ans ^= ll(sum[n - k + 1] - sum[n + 1] + p) * inv[n] % p;
	}
	printf("%d", ans);
}
```
