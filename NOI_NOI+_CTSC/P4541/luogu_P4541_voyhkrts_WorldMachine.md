搞笑来的吧。

翻译一下，给定数字串，求所有划分方案的 $\text{fib}_{\text{sum}-1}$ 之和，其中 $\text{sum}$ 为每段数值的和。

设 $f_i$ 表示考虑 $[1,i]$，所有转移矩阵的和，有：
$$
\begin{aligned}
f_i&=\sum_{j=0}^{i-1}f_j\begin{bmatrix}1&1\\1&0\end{bmatrix}^{s_i-10^{i-j}s_j}\\&=\begin{bmatrix}1&1\\1&0\end{bmatrix}^{s_i}\sum_{j=0}^{i-1}f_j\left(\begin{bmatrix}0&1\\1&-1\end{bmatrix}^{s_j}\right)^{10^{i-j}}
\end{aligned}
$$
再有 $A^{s_i}=(A^{s_{i-1}})^{10}\times A^{\text{str}_i}$，直接实现就是 $\mathcal O(N^2)$ 的了。

对。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef array<int, 4> mat;
const int N = 1005, P = 1e9 + 7;
const mat I = {1, 0, 0, 1};
int n; char s[N];
mat p[10], q[10], a[N], b[N], f[N];
inline void operator+=(mat &a, const mat &b) {
	(a[0] += b[0]) >= P && (a[0] -= P);
	(a[1] += b[1]) >= P && (a[1] -= P);
	(a[2] += b[2]) >= P && (a[2] -= P);
	(a[3] += b[3]) >= P && (a[3] -= P);
}
inline mat operator*(const mat &a, const mat &b) {
	mat c;
	c[0] = ((ll)a[0] * b[0] + (ll)a[1] * b[2]) % P;
	c[1] = ((ll)a[0] * b[1] + (ll)a[1] * b[3]) % P;
	c[2] = ((ll)a[2] * b[0] + (ll)a[3] * b[2]) % P;
	c[3] = ((ll)a[2] * b[1] + (ll)a[3] * b[3]) % P;
	return c;
}
inline mat qpow(const mat &a) { mat b = a * a; b = b * b * a; return b * b; }
int main() {
	scanf("%d%s", &n, s + 1);
	for (int i = 1; i <= n; i++) s[i] -= '0';
	p[0] = q[0] = a[0] = b[0] = f[0] = I;
	p[1][0] = p[1][1] = p[1][2] = q[1][1] = q[1][2] = 1, q[1][3] = P - 1;
	for (int i = 2; i < 10; i++) p[i] = p[i - 1] * p[1], q[i] = q[i - 1] * q[1];
	for (int i = 1; i <= n; i++) a[i] = qpow(a[i - 1]) * p[s[i]], b[i] = qpow(b[i - 1]) * q[s[i]];
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j < i; j++) b[j] = qpow(b[j]), f[i] += f[j] * b[j];
		f[i] = f[i] * a[i];
	}
	cout << f[n][3];
}
```
