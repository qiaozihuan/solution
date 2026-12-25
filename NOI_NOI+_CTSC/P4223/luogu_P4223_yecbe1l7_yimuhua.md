#### 题意
---
给定一个排列，$k$ 次随机交换两个位置，求所有可能的最终排列的逆序对数之和。

#### 思路
---
设初始序列为 $a$，最终序列为 $p$。

考虑对于一对 $a_i=A,a_j=B$ 计算贡献。则对于所有 $p_i\not=a_i$，其方案数相同。那么设 $p_i\not=a_i$ 时为 $p_i=C$，可以归类为 $7$ 种情况：

$(A,B),(A,C),(B,A),(B,C),(C,A),(C,B),(C,C)$

令这些情况从左至右标号为 $0-6$，令矩阵 $A_{i,j}$ 表示一次交换使得状态从 $i$ 变为 $j$，则 $A=$

$\begin{vmatrix}{n-2\choose2}&n-2&1&0&0&n-2&0\\1&{n-2\choose2}+n-3&0&1&1&0&n-3\\1&0&{n-2\choose2}&n-2&n-2&0&0\\0&1&1&{n-2\choose2}+n-3&0&1&n-3\\0&1&1&0&{n-2\choose2}+n-3&1&n-3\\1&0&0&1&1&{n-2\choose2}+n-3&n-3\\0&1&0&1&1&1&{n\choose2}-4\end{vmatrix}$

令 $S$ 为初始状态，即 $(0,0)$ 位置为 $1$，其余位置为 $0$ 的长度为 $7$ 的行向量。则 $(S\times A^k)_{0,i}$ 即为 $k$ 次交换后变成状态 $i$ 的方案数。

暴力就是枚举 $i,j$ 计算，使用 $BIT$ 维护即可 $O(n\log n)$。

#### 代码
---
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7;
int n, m, ans, a[500005], s[500005];
struct node {
	int a[7][7];
	node() {
		memset(a, 0, sizeof(a));
	}
	friend node operator * (node A, node B) {
		node C;
		for(int i = 0; i < 7; i++)
			for(int j = 0; j < 7; j++)
				for(int k = 0; k < 7; k++)
					C.a[i][j] = (C.a[i][j] + 1ll * A.a[i][k] * B.a[k][j]) % mod;
		return C;
	}
}S, A;
int Sum(int x, int y) {
	return (x += y) >= mod ? (x - mod) : x;
}
int Sub(int x, int y) {
	return (x -= y) < 0 ? (x + mod) : x;
}
void add(int &x, int v) {
	(x += v) >= mod ? (x -= mod) : 0;
	return;
}
int f(int x) {
	return (1ll * x * (x - 1) >> 1) % mod;
}
int fpow(int x, int y) {
	int s = 1;
	while(y) {
		if(y & 1)
			s = 1ll * s * x % mod;
		x = 1ll * x * x % mod, y >>= 1;
	}
	return s;
}
void fpow(int y) {
	S.a[0][0] = 1;
	while(y) {
		if(y & 1)
			S = S * A;
		A = A * A, y >>= 1;
	}
	return;
}
struct BIT {
	int t[500005];
	int lowbit(int x) {
		return x & -x;
	}
	void update(int x, int v) {
		while(x <= n)
			t[x] += v, x += lowbit(x);
		return;
	}
	int query(int x) {
		int s = 0;
		while(x)
			s += t[x], x -= lowbit(x);
		return s;
	}
}T;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m, A.a[0][0] = A.a[2][2] = f(n - 2);
	A.a[0][1] = A.a[0][5] = A.a[2][3] = A.a[2][4] = n - 2;
	A.a[1][1] = A.a[3][3] = A.a[4][4] = A.a[5][5] = Sum(f(n - 2), Sub(n, 3));
	A.a[1][6] = A.a[3][6] = A.a[4][6] = A.a[5][6] = Sub(n, 3);
	A.a[6][6] = Sub(f(n), 4);
	A.a[0][2] = A.a[1][0] = A.a[1][3] = A.a[1][4] = A.a[2][0] = A.a[3][1] = A.a[3][2] = A.a[3][5] = A.a[4][1] = A.a[4][2] = A.a[4][5] = A.a[5][0] = A.a[5][3] = A.a[5][4] = A.a[6][1] = A.a[6][3] = A.a[6][4] = A.a[6][5] = 1;
	fpow(m);
	for(int i = 1; i <= n; i++)
		cin >> a[i];
	int i2 = fpow(2, mod - 2), in2 = fpow(n - 2, mod - 2);
	for(int i = 1; i <= n; i++) {
		int tmp = T.query(a[i]);
		ans = (ans + 1ll * S.a[0][0] * (i - 1 - tmp)) % mod;
		ans = (ans + 1ll * S.a[0][2] * tmp) % mod;
		ans = (ans + (1ll * tmp * (n - a[i]) + 1ll * (i - 1 - tmp) * (n - a[i] - 1)) % mod * S.a[0][5] % mod * in2) % mod;
		ans = (ans + (1ll * tmp * (a[i] - 2) + 1ll * (i - 1 - tmp) * (a[i] - 1)) % mod * S.a[0][3] % mod * in2) % mod;
		ans = (ans + 1ll * S.a[0][6] * (n - i) % mod * i2) % mod, T.update(a[i], 1);
	}
	memset(T.t, 0, sizeof(T.t));
	for(int i = n; i; i--) {
		int tmp = T.query(a[i]);
		ans = (ans + (1ll * tmp * (a[i] - 2) + 1ll * (n - i - tmp) * (a[i] - 1)) % mod * S.a[0][1] % mod * in2) % mod;
		ans = (ans + (1ll * tmp * (n - a[i]) + 1ll * (n - i - tmp) * (n - a[i] - 1)) % mod * S.a[0][4] % mod * in2) % mod;
		T.update(a[i], 1);
	}
	cout << ans;
	return 0;
}
```
