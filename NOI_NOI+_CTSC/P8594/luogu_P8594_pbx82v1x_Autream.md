## 题意简述
你有 $1\times x$（$x$ 为任意正整数）的矩形各无穷多个和一个 $2\times n$ 的网格，请求出恰好选择其中 $k$ 个矩形（可以选择相同的矩形）**不重不漏**地铺满整个网格的方案数。矩形可以旋转。
## 题目分析
计数好题！

容易发现一个性质：只有大小为 $1 \times 2$ 的长方形竖着放对答案有影响。

先考虑如果没有竖着放的长方形怎么做。

显而易见地，可以使用插板法，将大长方形的两排拼成一排，两排的交界处必须分开（插一块板子），于是变成了将 $k - 2$ 块板插入 $2n - 2$ 个空，方案数为 $\begin{pmatrix} 2n - 2 \\ k - 2 \end{pmatrix} \ (*)$。
对于竖着放的长方形，假设使用了 $i$ 个，将 $2 \times n$ 的长方形分成了 $j$ 部分（竖着的长方形所在的地方不算做一部分）。

**$i$ 个竖着的长方形的放法：**

使用插板法，将分成的 $j$ 段想成 $j$ 块板子，每个竖着的长方形的左右都可以插一板，一共有 $i + 1$ 个空，$j$ 块板，方案数为 $\begin{pmatrix} i + 1 \\ j \end{pmatrix}$。

**$j$ 段中每段分配个数的方案：**

此时还剩下 $n - i$ 列，这些列分配给 $j$ 段，同样使用插板法，相当于 $n - i - 1$ 个空，插 $j - 1$ 块板子，方案数为 $\begin{pmatrix} n - i - 1 \\ j - 1 \end{pmatrix}$。

将网格分为 $j$ 段后，设第 $l$ 段有 $s_l$ 列，使用了 $c_l$ 个长方形，则由 $(*)$ 式可得这一种分法（$i$ 个竖着的，$j$ 段）的方案数为：

$$
\sum _{所有可能的 s, c }\prod _{l = 1} ^ j \begin{pmatrix} 2s_l - 2 \\ c_l - 2 \end{pmatrix}
$$

~~查阅 OI Wiki 可以~~发现，此式子可以用范德蒙德卷积的思想化简（以下摘自 [OI Wiki](https://oi-wiki.org/math/combinatorics/vandermonde-convolution/)）：
> 范德蒙德卷积公式：
> $$
>	\sum _{i = 0} ^k \begin{pmatrix} n \\ i \end{pmatrix}\begin{pmatrix} m \\ k - i \end{pmatrix} = \begin{pmatrix} n + m \\ k \end{pmatrix}
> $$
> 若考虑其组合意义证明：
> 
> 在一个大小为 $n+m$ 的集合中取出 $k$ 个数，可以等于把大小为 $n+m$ 的集合拆成两个集合，大小分别为 $n$ 与 $m$，然后从 $n$ 中取出 $i$ 个数，从 $m$ 中取出 $k-i$ 个数的方案数。由于我们有了对于 $i$ 的枚举，于是只需要考虑一种拆法，因为不同的拆法之间是等价的。
  
回到要求的问题本身，考虑其组合意义：在大小为分别为 $2s_l - 2$ 的集合里，每个集合分别取出 $c_l - 2$ 个数的方案数，并且 $\sum 2s_l - 2 = 2n - 2i - 2j$，$\sum c_l - 2 = k - i - 2j$。根据范德蒙德卷积的思想可得，这其实就是从大小为 $2n - 2i - 2j$ 的集合里取出 $k - i - 2j$ 个数，方案数为 $\begin{pmatrix} 2n - 2i - 2j \\ k - i - 2j \end{pmatrix}$。

考虑枚举 $i$ 和 $j$，其总答案为：
$$
\sum _{i = 0} ^k \sum _{j = 0} ^k \begin{pmatrix} i + 1 \\ j \end{pmatrix}\begin{pmatrix} n - i - 1 \\ j - 1 \end{pmatrix}\begin{pmatrix} 2n - 2i - 2j \\ k - i - 2j \end{pmatrix} + [n=k]
$$

时间复杂度 $O(k^2)$，注意空间限制。
## AC Code
```cpp
// Problem: P8594 「KDOI-02」一个仇的复
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P8594
// Memory Limit: 512 MB
// Time Limit: 3000 ms
// Date: 2024/12/03 21:06:04
// Author: Li_Feiy

#include <bits/stdc++.h>
#define arrout(a, n) rep(i, 1, n) printk(a[i])
#define arrin(a, n) rep(i, 1, n) a[i] = read()
#define rep(i, x, n) for(int i = x; i <= n; i++)
#define dep(i, x, n) for(int i = x; i >= n; i--)
#define erg(i, x) for(int i = head[x]; i; i = e[i].nex)
#define dbg(x) std::cout << #x << ":" << x << " "
#define mem(a, x) memset(a, x, sizeof a)
#define all(x) x.begin(), x.end()
#define arrall(a, n) a + 1, a + 1 + n
#define PII std::pair<int, int>
#define m_p std::make_pair
#define u_b upper_bound
#define l_b lower_bound
#define p_b push_back
#define CD const double
#define CI const int
#define int long long
#define il inline
#define ss second
#define ff first
#define itn int
int read() {
	char ch = getchar();
	int r = 0, w = 1;
	while(ch < '0' || ch > '9') w = ch == '-' ? -1 : w, ch = getchar();
	while(ch >= '0' && ch <= '9') r = (r << 3) + (r << 1) + (ch ^ 48), ch = getchar();
	return r * w;
}

void print(int x) {
	if(x < 0) putchar('-'), x = -x;
	if(x >= 10) print(x / 10);
	putchar(x % 10 + '0');
}template<typename ...Args>
void print(int t, Args... args) { print(t), print(args...); }

void printl(int x) { print(x), putchar('\n'); }
template<typename ...Args>
void printl(int t, Args... args) { printl(t), printl(args...); }

void printk(int x) { print(x), putchar(' '); }
template<typename ...Args>
void printk(int t, Args ... args) { printk(t), printk(args...); }
CI N = 4e7 + 5, MOD = 998244353;
int n, k, ans;
signed fac[N], inv[N];
int qpow(int a, int b) {
	int ans = 1;
	while(b) {
		if(b & 1) ans = ans * a % MOD;
		a = a * a % MOD;
		b >>= 1;
	}
	return ans;
}
void pre(int n) {
	fac[0] = inv[0] = 1;
	rep(i, 1, n) fac[i] = fac[i - 1] * i % MOD;
	inv[n] = qpow(fac[n], MOD - 2);
	dep(i, n - 1, 1) inv[i] = inv[i + 1] * (i + 1) % MOD;
}
int C(int m, int n) { return n < m || n < 0 || m < 0 ? 0 : 1ll * fac[n] * inv[n - m] % MOD * 1ll * inv[m] % MOD; }
signed main() {
	n = read(), k = read();
	pre(N - 5);
	rep(i, 0, k) rep(j, 0, k) ans = (ans + 
		C(k - i - 2 * j, 2 * n - 2 * i - 2 * j) * 
		C(j, i + 1) % MOD * 
		C(j - 1, n - i - 1) % MOD
	) % MOD;
	print(ans + (n == k));
	return 0;
}
```
