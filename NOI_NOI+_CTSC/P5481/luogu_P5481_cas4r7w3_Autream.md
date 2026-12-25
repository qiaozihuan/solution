## 题意简述
$n \times m$ 的表格，每个格子填一个 $1 \sim k$ 的整数，要求每行互不相同且单调不减的方案数，对 $p$ 取模，不保证 $p$ 是质数。
## 题目分析
这道计数难点在于 $p$ 不一定是个质数，所以不能用预处理阶乘逆元。

发现行与行之间的联系并不是特别大，只需要保证不完全相同，可以随便排列。设每行的方案数为 $s$，那么总共的答案即为 $A_s ^n$。

由于每一列要求单调不减，所以我们只要确定了每一列有哪些数，这一列的排列就是唯一的，于是可以把每一列排列的方案数看作将 $m$ 个球放入 $k$ 个盒子里面，每个盒子可以为空，根据插板法，此方案数为 $\begin{pmatrix} m + k - 1 \\ k - 1 \end{pmatrix}$。

展开可得：
$$\begin{pmatrix} m + k - 1 \\ k - 1 \end{pmatrix} = \frac{\prod _{i = 0} ^{m - 1} (k - i)}{m!}$$

注意到分子分母都只有 $m$ 项，用质数对 $k, k + 1, \dots, k + m - 1$ 约分即可。
## AC Code
```cpp
// Problem: P5481 [BJOI2015] 糖果
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P5481
// Memory Limit: 500 MB
// Time Limit: 1000 ms
// Date: 2024/12/09 20:36:59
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

CI N = 2e5 + 5;
int n, m, k, ans, MOD, prod, b[N], p[N], s[N], vis[N];
void init(int n) {
	for(int i = 2; i <= n; i ++) {
		if(!vis[i]) p[++p[0]] = i;
		for(int j = 1; j <= p[0] && p[j] * i <= n; j ++) {
			vis[p[j] * i] = 1;
			if(!(i % p[j])) break;
		}
	}
	rep(i, 1, p[0]) {
		int base = p[i];
		while(m / base >= 1) b[i] += m / base, base *= p[i];
	}
}
int qpow(int a, int b) {
	int ans = 1;
	while(b) {
		if(b & 1) ans = ans * a % MOD;
		a = a * a % MOD;
		b >>= 1;
	}
	return ans;
}
signed main() {
	n = read(), m = read(), k = read(), MOD = read();
	init(N);
	rep(i, 1, m) s[i] = m + k - i;
	rep(i, 1, p[0]) for(int j = (m + k - 1) % p[i] + 1; j <= m && b[i]; j += p[i]) while(b[i] && !(s[j] % p[i])) b[i] --, s[j] /= p[i];
	ans = prod = 1;
	rep(i, 1, m) (prod *= s[i]) %= MOD;
	rep(i, 0, n - 1) (ans *= (prod - i)) %= MOD;
	print(ans);
	return 0;
}
```
