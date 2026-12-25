容易有 $n^2$ 做法为 $dp_{i,j}$ 表示一只在 $i$ 位置的猫猫在总共有 $j$ 只猫的时候不被摸的概率。

发现猫猫不在 $t_0$ 时被摸的概率与后面的猫猫是否被摸没有关系，于是我们可以 $O(n)$ 地计算 $f_i$ 表示 $i$ 位置的猫猫不到 $t_0$ 就被摸的概率，转移式为 $f_i=\frac{pre_i-pre_{i-1}}{pre_i}+\frac{pre_{i-1}}{pre_i}f_{i-1}$，其中 $pre_i$ 是 $\le i$ 的喜欢数个数。

观察 $k=0$ 的部分分可以发现，一只猫不被摸的必要条件是后面的所有猫都到不了 $t_0$ 就被摸。所以最终答案即为 $(1-f_i)\prod_{j>i} f_j$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int read() {
	int f = 1, x = 0;
	char c = getchar();
	while (c < '0' || c > '9') {
		if (c == '-')f = -1;
		c = getchar();
	}
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return f * x;
}
void write(int x) {
	if (x < 0) {
		putchar('-');
		x = -x;
	}
	if (x > 9)write(x / 10);
	putchar(x % 10 + '0');
}
const int N = 1e6 + 10, MOD = 998244353, INF = 0x3f3f3f3f;
int qpow(int a, int b) {
	int r = 1;
	while (b) {
		if (b & 1)r = (1ll * r * a) % MOD;
		a = (1ll * a * a) % MOD;
		b >>= 1;
	}
	return r;
}
int n, k, f[N], pre[N], prod = 1, ans[N];
signed main() {
	//freopen("t3.in", "r", stdin);
	//freopen("t3.out", "w", stdout);
	
	n = read(), k = read();
	pre[1] = 1;
	for (int i = 1; i <= k; i++)pre[read()] = 1;
	for (int i = 1; i <= n; i++)pre[i] += pre[i - 1];
	for (int i = 2; i <= n; i++) {
		int inv = qpow(pre[i], MOD - 2);
		f[i] = (1ll * (pre[i] - pre[i - 1]) * inv + ((1ll * pre[i - 1] * inv) % MOD) * f[i - 1]) % MOD;
	}
	for (int i = n; i >= 1; i--) {
		ans[i] = (1ll * (1 - f[i]) * prod) % MOD;
		if (ans[i] < 0)ans[i] += MOD;
		prod = (1ll * prod * f[i]) % MOD;
	}
	for (int i = 1; i <= n; i++) {
		write(ans[i]);
		if(i != n)putchar(' ');
	}
	return 0;
}
```
