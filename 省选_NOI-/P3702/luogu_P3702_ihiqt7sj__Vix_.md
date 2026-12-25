[原题链接](https://www.luogu.com.cn/problem/P3702)

---

## 分析

首先简单容斥，答案就是**所有数**组成序列的方案数减去**非质数**组成序列的方案数。

发现可以分开来 DP。先记下 $all_i$ 表示模 $p$ 为 $i$ 的数的个数，$oup_i$ 表示模 $p$ 为 $i$ 的非质数的个数。用 $f_{i,j}$ 表示选完前 $i$ 个数，选的数和为 $j$ 且选的数是**所有数**的方案数，$g_{i,j}$ 表示选完前 $i$ 个数，选的数和为 $j$ 且选的数是**非质数**的方案数。

枚举第 $i$ 个数选的是 $k$，那么转移是简单的：

$$f_{i,j}=\sum f_{i-1,(j-k+p)\bmod p}\times all_k$$
$$g_{i,j}=\sum g_{i-1,(j-k+p)\bmod p}\times oup_k$$

边界： $f_{0,0}=g_{0,0}=1$，答案就是 $f_{n,0}-g_{n,0}$。

这样子是 $O(np^2)$ 的，显然过不了。

## 优化

观察 DP 式子，发现是矩阵乘法优化 DP 的模样。对于 $f$ 的转移矩阵 $A$，显然有 $A[i][j]=all[(j-i+p)\bmod p]$，$g$ 这边也同理。

时间复杂度来到了 $O(p^3 \log n)$。

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 110, M = 3e6 + 10, mod = 20170408;
int prime[M], cnt;
int n, m, p, all[N], oup[N];
bool vis[M << 3];

struct Matrix {
	int a[N][N];
	Matrix() {
		memset(a, 0, sizeof a);
	}
	void e() {
		for (int i = 0; i < p; i++) a[i][i] = 1;
	}
	Matrix operator* (Matrix t) {
		Matrix res;
		for (int i = 0; i < p; i++)
			for (int j = 0; j < p; j++)
				for (int k = 0; k < p; k++)
					res.a[i][j] = (res.a[i][j] + 1ll * a[i][k] * t.a[k][j] % mod) % mod;
		return res;
	}
} A, B;

void init(int n) {
	vis[1] = true;
	for (int i = 2; i <= n; i++) {
		if (!vis[i]) prime[++cnt] = i;
		for (int j = 1; j <= cnt && i <= n / prime[j]; j++) {
			vis[i * prime[j]] = true;
			if (i % prime[j] == 0) break;
		}
	}
}

Matrix pwr(Matrix A, int k) {
	Matrix res; res.e();
	while (k) {
		if (k & 1) res = res * A;
		A = A * A;
		k >>= 1;
	}
	return res;
}

int main() {
	scanf("%d%d%d", &n, &m, &p);
	init(m);
	for (int i = 1; i <= m; i++) {
		all[i % p]++;
		if (vis[i]) oup[i % p]++;
	}
	for (int i = 0; i < p; i++)
		for (int j = 0; j < p; j++) {
			A.a[i][j] = all[(j - i + p) % p];
			B.a[i][j] = oup[(j - i + p) % p];
		}
	A = pwr(A, n); B = pwr(B, n);
	int ans = (A.a[0][0] - B.a[0][0] + mod) % mod;
	printf("%d", ans);
	return 0;
}
```
