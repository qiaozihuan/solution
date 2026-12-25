把原问题看成一个 $a$ 与 $b$ 的匹配，考虑将 $\min\{a_i,b_{\pi(i)}\}$ 的贡献拆开。

有点像的题目：[ABC134F](https://www.luogu.com.cn/problem/AT_abc134_f)。不过那题两个都是排列，若 $j>i$，则 $b_j>a_i$，一定是 $a_i$ 做出贡献。

其实也很好办，只需要把 $a,b$ 放到一起从小到大排个序即可，此时 $\min$ 取的就是下标更小的那个。

设 $g_{i,j}$ 表示考虑前 $i$ 个数，已经匹配了 $j$ 对的 $f$ 的和。以第 $i$ 个数是原本的 $a_k$ 为例：

- $i$ 等着后面匹配：$g_{i,j}\leftarrow g_{i-1,j}\times a_k$
- $i$ 与前面没匹配的任意一个匹配，要求前 $i$ 个数原本在 $b$ 序列中的数的个数 $s$ 大于等于 $j$：$g_{i,j}\leftarrow g_{i-1,j-1}\times (s-j+1)$

答案即为 $\frac{g_{2n,n}}{n!}$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5005, P = 998244353; 
struct node { int w, op; } a[N];
int f[N][N];
int qpow(int a, int b = P - 2) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % P;
		a = a * a % P; b >>= 1; 
	}
	return res;
}
signed main() {
	int n, ans = 1; cin >> n;
	for (int i = 1; i <= n; i++) 
		cin >> a[i].w, a[i].op = 0, ans = ans * i % P;
	for (int i = n + 1; i <= 2 * n; i++) 
		cin >> a[i].w, a[i].op = 1;
	n <<= 1; f[0][0] = 1;
	sort(a + 1, a + 1 + n, [](node x, node y) { return x.w < y.w; });
	for (int i = 1, sa = 0, sb = 0; i <= n; i++) {
		(!a[i].op ? sa++ : sb++);
		for (int j = 0; j <= min(sa, sb); j++) {
			f[i][j] = f[i - 1][j] * a[i].w % P; int t = (!a[i].op ? sb : sa);
			if (j && t >= j) f[i][j] = (f[i][j] + f[i - 1][j - 1] * (t - j + 1) % P) % P; 
		}
	}
	cout << qpow(ans) * f[n][n >> 1] % P;
	return 0;
}
```
