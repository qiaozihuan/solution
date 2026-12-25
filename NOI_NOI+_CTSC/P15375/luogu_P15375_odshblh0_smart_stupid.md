这个题可以用一种名叫“变进制”的小技巧解决。具体地说，假设 $C$ 是一个正整数序列，一个 $C$ 进制数 $X$ 所代表的值就是 $\sum\limits_{i=0}^\infin X_i\prod\limits_{j=0}^{i-1}C_j$。

在绝大多数时候，我们都用高精度存储和运算大数。平时使用的高精度一般是以十进制的形式存储大数。在这道题中，如果使用高精度求解，我们每一次求值都需要一次高精度取余，复杂度爆炸，不妙！

不过，我们发现，如果一个数要对 $2^i$ 取余，答案就是这个数在二进制表示下后 $i$ 位。如果这道题中也可以用类似的方法取余就方便了。欸，变进制！我们令 $B(i_0)$ 代表 $\prod\limits_{i=1}^{i0}a_i$，将 $B(i_0)$ 以 $b$ 进制存储，$f(i_0, j_0)$ 的答案就是 $B(i_0)$ 在 $b$ 进制表示下的后 $j$ 位。

如何快速求出 $B(x)$？很简单，$B(x)=B(x-1)a_x$，大数乘上小数的方法类比高精度，可以做到 $O(m)$ 乘法。对于每一个 $x$，要统计答案只需要将 $B(x)$ 从低到高扫一遍就可以算出答案。时间复杂度 $O(nm+m\log m)$，轻松 AC！

## Code：

```
#include <bits/stdc++.h>
typedef long long ll;
typedef double lf;
typedef long double ld;
typedef unsigned long long ull;
using namespace std;
int n, m;
const ll mod1 = 998244353, mod2 = 1000000007;
ll a[5010], b[5010], b1[5010], pre[5010];
void change() {
	for (int i = 1; i <= m + 1; i++) {
		b1[i + 1] += b1[i] / b[i];
		b1[i] %= b[i];
	}
}
ll fpow(ll a, ll b, ll mod) {
	ll ans = 1;
	while (b) {
		if (b & 1) ans = ans * a % mod;
		a = a * a % mod, b >>= 1;
	}
	return ans;
}
ll pow1[5010];
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	a[n + 1] = mod2;
	pre[0] = 1;
	for (int i = 1; i <= m; i++) {
		cin >> b[i];
		pre[i] = pre[i - 1] * b[i] % mod1;
	}
	b[m + 1] = mod2;
	b1[1] = a[1];
	for (int i = 0; i <= 5000; i++) {
		pow1[i] = fpow(mod1, i, mod2);
	}
	for (int i = 1; i <= n; i++) {
		change();
		ll ans1 = 0, ans = 0;
		for (int j = 1; j <= m; j++) {
			ans1 = (ans1 + b1[j] * pre[j - 1]) % mod1;
			ans = (ans + pow1[m - j] * ans1) % mod2;
		}
		cout << ans << '\n';
		for (int j = 1; j <= m; j++) b1[j] *= a[i + 1];
	}
	return 0;
}
```
