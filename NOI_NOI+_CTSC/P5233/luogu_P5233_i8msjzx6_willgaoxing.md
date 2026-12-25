[题目传送门](https://www.luogu.com.cn/problem/P5233)
### Part 1：求每个戒指有多少种方案
这一部分与 [P4980 【模板】Pólya 定理](https://www.luogu.com.cn/problem/P4980) 非常相似。方案数 $$\displaystyle \begin{aligned} k=\frac{1}{M}\sum_{i=1}^{M} R^{gcd(i, M)}=\frac{1}{M}\sum_{d \mid M}{R^d \varphi(\frac{M}{d})} \end{aligned}$$。直接 $O(\sqrt n)$ 地枚举因子并暴力算 $\varphi$ 即可。
### Part 2：求 $n$ 个戒指排列有多少种方案
::::warning[错误的结论1]
$ans=k\cdot(k-1)^{N-1}$

因为“纪念品两侧戒指不同”。
::::
::::warning[错误的结论2]
那么 $ans=k\cdot(k-1)^{N-2}\cdot(k-2)$ 对吗？

也不对。因为第 $1$ 个戒指可能与第 $n-1$ 个戒指本质相同。 
::::
讲一个比较好理解的方法：DP。

设 $dp_{i,0/1}$ 表示 $1\sim i$ 个戒指已经排好，相邻不同且第 $1$ 个与第 $i$ 个戒指本质不相同/相同。

::::info[转移方程]
$dp_{1,1}=k-1$

$dp_{i,0}=(k-2)dp_{i-1,0}+(k-1)dp_{i-1,1}$

$dp_{i,1}=dp_{i-1,0}$
::::
显然答案为 $dp_{N,0}$。

直接暴力 DP 肯定会超时，考虑使用矩阵快速幂优化。

::::info[转移矩阵就应该不用多说了吧……]
$A=\begin{bmatrix} 0 & k-1 \end{bmatrix}$

$B=\begin{bmatrix} k-2 & 1 \\ k-1 & 0 \end{bmatrix}$

$Ans=A \cdot B^{N-1}$
::::
### Part 3：取模

注意到模数 $p$ 较小且 $M \le 10^9$。

那么 $M$ 有可能与 $p$ 不互质，即不存在逆元。

注意到 $m<p^2$，可以考虑对 $p^2$ 取模的结果。那么可以先乘 $\displaystyle \frac mp$ 在模 $p^2$ 意义下的逆元，再除以 $p$。

**注意要开 __int128。**

::::success[AC Code]
```c++
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
const int p = 3214567;
const ll mod = 1ll * p * p;
__int128 qpow(ll a, ll b, ll mod) {
	__int128 ans = 1;
	for ( ; b; a = (__int128)a * a % mod, b >>= 1) if (b & 1) ans = ans * a % mod;
	return ans;
}
__int128 phi(ll n) {
	__int128 ans = n;
	for (ll i = 2; i * i <= n; i++) {
		if (n % i == 0) {
			ans = ans / i * (i - 1);
			while (n % i == 0) n /= i;
		}
	}
	if (n > 1) ans = ans / n * (n - 1);
	return ans % mod;
}
struct Matrix {
	int n, m;
	vector <vector<ll> > a;
	Matrix(int r, int c): n(r), m(c) {
        a.assign(n, vector<ll>(m));
	}
	vector<ll>& operator[] (int i) { return a[i]; }
	const vector<ll>& operator[] (int i) const { return a[i]; }
	Matrix operator * (const Matrix &b) const {
		Matrix c(n, b.m);
		for (int i = 0; i < n; i++) for (int j = 0; j < b.m; j++) for (int k = 0; k < m; k++) {
			c[i][j] += a[i][k] * b[k][j] % p;
			c[i][j] %= p;
		}
		return c;
	}
	Matrix qpow(ll k) {
		Matrix ans(n, n);
		for (int i = 0; i < n; i++) ans[i][i] = 1;
		for (Matrix A = *this; k; A = A * A, k >>= 1) if (k & 1) ans = ans * A;
		return ans;
	}
};
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
	ll n, m, k;
	cin >> n >> m >> k;
	__int128 sum = 0;
	for (ll i = 1; i * i <= m; i++) {
		if (m % i) continue;
		sum = (sum + qpow(k, i, mod) * phi(m / i) % mod) % mod;
		if (i * i != m) sum = (sum + qpow(k, m / i, mod) * phi(i) % mod) % mod;
	}
	if (m % p) sum = sum * qpow(m % p, p - 2, p) % p;
	else sum = sum / p * qpow(m / p, p - 2, p) % p;
	Matrix a(1, 2), b(2, 2);
	a[0] = {0, sum};
	b[0] = {sum - 2, 1};
	b[1] = {sum - 1, 0};
	Matrix c = a * b.qpow(n - 1);
	cout << c[0][0];
    return 0;
}
```
::::
