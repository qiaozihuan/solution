映射，还是单射，想到函数。

我们发现每次是令 $f(x_i) = y_i$，可以想到拉格朗日插值构造出这个函数，对 $10^9 + 7$ 取模即可用 $30 \times n$ 个 bit 压缩掉这个多项式函数。

然后问题变成拉格朗日插值怎么插出来具体的多项式。

这其实是能做的，但要写多项式除法，比较麻烦的说。

注意到题目允许 $\Theta(n^3)$ 的时间复杂度。

于是我们考虑将 $x = 1 \dots n$ 的点值求出来压缩，然后解压的时候就将这些点值拉出来拉插就行了。

这是题解做法。

然后你发现可以直接高斯消元求它的系数，复杂度一样，代码难度似乎更低。

代码使用高斯消元，时间复杂度 $\Theta(n^2(n + \log p))$，可以通过。

[qoj 提交记录](https://qoj.ac/submission/547809)

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 2e5 + 10, mod = 1e9 + 7; 
inline ll ksm(ll a, int b = mod - 2) {
	ll ls = 1;
	while (b) {
		if (b & 1) ls = ls * a % mod;
		a = a * a % mod; b >>= 1;
	}
	return ls;
}
ll a[105][105], ans[105]; int T, n, q, k; char wx[maxn];
inline ll qwq(ll x) {
	ll w = 1, s = 0;
	for (int i = n; i >= 1; i--) s = (s + ans[i] * w % mod) % mod, w = w * x % mod;
	return s;
}
int main() {
	scanf("%d", &T);
	if (T == 1) {
		scanf("%d", &n);
		for (int i = 1, x, y; i <= n; i++) {
			scanf("%d%d", &x, &y); ll w = 1;
			for (int j = n; j >= 1; j--) a[i][j] = w, w = w * x % mod;
			a[i][n + 1] = y;
		}
    	for (int i = 1; i <= n; i++) {
        	for (int j = i + 1; j <= n; j++) {
            	while (a[i][i]) {
                	ll idk = a[j][i] / a[i][i];
                	for (int k = i; k <= n + 1; k++) a[j][k] = (a[j][k] - idk * a[i][k] % mod + mod) % mod;
                	swap(a[i], a[j]); 
            	}
            	swap(a[i], a[j]); 
   	    	}
    	}
    	for (int i = n; i >= 1; i--) {
    		for (int j = i + 1; j <= n; j++) a[i][n + 1] = ((a[i][n + 1] - ans[j] * a[i][j] % mod) % mod + mod) % mod;
    		ans[i] = a[i][n + 1] * ksm(a[i][i]) % mod;
		}
		printf("%d\n", 30 * n);
		for (int i = 1; i <= n; i++) printf("%s", bitset<30>(ans[i]).to_string().c_str());
	} else {
		scanf("%d%d%d%s", &n, &q, &k, wx + 1); int p = 0;
		for (int i = 1; i <= k; i += 30) {
			++p;
			for (int j = i; j < i + 30; j++) ans[p] = ans[p] * 2 + (wx[j] - '0');
		}
		while (q--) {
			ll x;
			scanf("%lld", &x);
			printf("%lld\n", qwq(x));
		}
	}
    return 0;
}
```
