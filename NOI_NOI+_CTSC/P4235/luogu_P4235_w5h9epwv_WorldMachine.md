好题。

设 $h_i(x)$ 表示第 $i$ 个串取 $\text{base}=x$ 时的哈希值。则：
$$
h_i(x)=\sum_{j=1}^{\text{len}}s_{i,j}x^{\text{len}-j}
$$
这是一个关于 $x$ 的多项式。求出所有 $h$ 的点值有两种方式，最暴力的是直接多点求值硬上。注意到 $p=2^{16}+1$，将长度直接设为 $2^{16}$ 跑 NTT，做完后数组中第 $j$ 位为 $[x^{g^j\bmod p}]h_{i}(x)$，刚好取遍 $2\sim p-1$，$[x^0]h_i$ 和 $[x^1]h_i$ 可以暴力求。

求出所有 $h$ 之后，问题转化为：有一个 $n\times x$ 的矩阵，你可以从每行当中选一个，问所有选法的颜色数之和。考虑对每个颜色单独计算贡献，正难则反计算有多少种选法中不包含该颜色。设第 $i$ 行的颜色 $j$ 个数为 $\text{cnt}_{i,j}$，则答案为：
$$
\sum\limits_{i=0}^{p-1}\left(x^n-\prod\limits_{j=1}^n(x-\text{cnt}_{j,i})\right)
$$
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 35, P = 1 << 16 | 5, nn = 1 << 16, p = 65537, g = 3;
int num, X, tax[P], gen[P], h[N][P], tmp[P], ans, cnt[N][P];
char str[P];
int qpow(int a, int b) {
	int c = 1;
	while (b) {
		if (b & 1) c = (ll)c * a % p;
		a = (ll)a * a % p, b >>= 1;
	}
	return c;
}
void init() {
	for (int i = 1; i < nn; i++) tax[i] = tax[i >> 1] >> 1 | (i & 1) << 15;
	gen[0] = 1;
	for (int i = 1; i <= nn; i++) gen[i] = (ll)gen[i - 1] * g % p;
}
void NTT(int a[]) {
	int w, x, y;
	for (int i = 1; i < nn; i++) if (i < tax[i]) swap(a[i], a[tax[i]]);
	for (int k = 1, l = nn >> 1; k < nn; k <<= 1, l >>= 1) {
		for (int i = 0; i < nn; i += k << 1) {
			for (int j = 0; j < k; j++) {
				w = gen[l * j];
				x = a[i + j], y = (ll)a[i + j + k] * w % p;
				a[i + j] = (x + y) % p, a[i + j + k] = (x - y + p) % p;
			}
		}
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> X >> num;
	init();
	for (int i = 1, len; i <= num; i++) {
		cin >> str, len = strlen(str);
		for (int j = 0; j < len; j++) h[i][j] = str[len - j - 1] - 'a' + 1;
		NTT(h[i]);
		memset(tmp, 0, sizeof(tmp));
		for (int j = 1; j < nn; j++) tmp[gen[j]] = h[i][j];
		for (int j = 1; j < nn; j++) h[i][j] = tmp[j];
		h[i][0] = str[len - 1] - 'a' + 1;
		h[i][1] = 0;
		for (int j = 0; j < len; j++) h[i][1] = (h[i][1] + str[j] - 'a' + 1) % p;
		for (int j = 0; j < X; j++) cnt[i][h[i][j]]++;
//		for (int j = 0; j < X; j++) cerr << h[i][j] << ' ';
//		cerr << '\n';
	}
	for (int i = 0, mul; i < p; i++) {
		mul = 1;
		for (int j = 1; j <= num; j++) mul = (ll)mul * (X - cnt[j][i]) % p;
//		cerr << i << ' ' << mul << '\n';
		ans = (ans + qpow(X, num) - mul + p) % p;
	}
	cout << (ll)ans * qpow(qpow(X, num), p - 2) % p;
}
```

好饿。
