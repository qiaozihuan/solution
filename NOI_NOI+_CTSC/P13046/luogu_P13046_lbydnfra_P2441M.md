## 题意

给定正整数 $d$ 和一个数字串 $s$，将其划分为若干连续的非空字串，求有多少种划分方案，使得对于任意两个相邻子串，它们所表示的整数至少有一个能被 $d$ 整除，答案对 $10^9+7$ 取模。多测，$1\leq T\leq 100$，$1\leq \lvert s\rvert\leq 10^5$，$1\leq d\leq 10^6$。

## 题解

随机开题，开出了远古时期 NOIP 模拟赛的 T1。

这个时限也太搞笑了，我交暴力的时候还数据分治了一下保命……

先考虑暴力 DP。令 $pre_i$ 表示 $\bmod{d}$ 意义下 $s[1,i]$ 所表示的整数，$f_{i,0/1}$ 表示划分 $s[1,i]$，$s_i$ 所在的段表示的数字能否被 $d$ 整除时的合法划分方案数。枚举最后一段为 $s[j,i]$，这一段所表示的数字就是 $pre_i-10^{i-j+1}pre_{j-1}$，那么转移即为

$$
\begin{cases}
f_{i,0}\leftarrow f_{i,0}+f_{j-1,1}&pre_i-10^{i-j+1}pre_{j-1}\not\equiv 0\pmod{d}\\
f_{i,1}\leftarrow f_{i,1}+f_{j-1,0}+f_{j-1,1}&pre_i-10^{i-j+1}pre_{j-1}\equiv 0\pmod{d}
\end{cases}
$$

这样我们就得到了 $\mathcal{O}(Tn^2)$ 的做法。

考虑如何优化。观察一个段的转移条件，以第二种转移为例，就是

$$
pre_i\equiv 10^{i-j+1}pre_{j-1}\pmod{d}
$$

不难看出，如果我们有 $\gcd(d,10)=1$，这是极好优化的。具体来说，此时 $10$ 在 $\bmod{d}$ 意义下存在逆元，那么上式化为

$$
10^{-i}pre_i\equiv 10^{-(j-1)}pre_{j-1}\pmod{d}
$$

对 $10^{-i}pre_i\bmod{d}$ 开桶即可 $\mathcal{O}(1)$ 转移。对于第一种转移，用 $\sum\limits_{0\leq j<i}{f_{j,1}}$ 减去 $\sum\limits_{0\leq j<i}[10^{-i}pre_i\equiv 10^{-(j-1)}pre_{j-1}\pmod{d}]f_{j,1}$ 即可。

尝试推广到 $\gcd(d,10)>1$ 的情况。考虑把 $d$ 的所有 $2,5$ 因子提出来，变为 $2^{c_2}5^{c_5}q$ 的形式。那么显然

$$
\begin{align*}
&pre_i\equiv 10^{i-j+1}pre_{j-1}\pmod{d}\\
\Leftrightarrow&pre_i\equiv 10^{i-j+1}pre_{j-1}\pmod{q}\land pre_i\equiv 10^{i-j+1}pre_{j-1}\pmod{2^{c_2}5^{c_5}}
\end{align*}
$$

令 $c=\max(c_2,c_5)$，显然 $c\leq \log_2d$。自然地按照 $c$ 和 $i-j+1$ 的大小关系进行分类讨论：

- $i-j+1\geq c$：这种情况下 $\bmod{2^{c_2}5^{c_5}}$ 的条件等价于 $pre_i\equiv 0\pmod{q}$，直接判就行了。对于 $\bmod{q}$ 的条件，我们有 $\gcd(q,10)=1$，按照上文的做法直接开桶做就行了。
- $i-j+1< c$：最多只有 $\mathcal{O}(\log d)$ 个这样的 $j$，暴力转移即可。

时间复杂度 $\mathcal{O}(T|s|\log{d})$。

我的实现由于边界原因，需要令 $c\leftarrow \max(c,1)$，不影响正确性。

一些警示：数据大概塞了一些 $d\leq 9$，我用了一些取模优化，忘记给 $s_i$ 模 $d$ 了，导致我一开始暴力也 WA 了。

## 代码

```cpp
#include <iostream>
#include <cstring>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
const int N = 1e5 + 5, V = 1e6 + 5, MOD = 1e9 + 7;

inline int add(int x, int y, int p) { return x += y, x >= p ? x - p : x; }
inline int sub(int x, int y, int p) { return x -= y, x < 0 ? x + p : x; }
inline void cadd(int &x, int y, int p) { x += y, x < p || (x -= p); }
inline void csub(int &x, int y, int p) { x -= y, x < 0 && (x += p); }

int T, n, d, q, inv, pre[N], f[N][2], g[V][2], pw1[N], pw2[N];
char s[N];

inline void exgcd(int a, int b, int &x, int &y) {
	if (!b) return x = 1, y = 0, void();
	exgcd(b, a % b, y, x), y -= a / b * x;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> T;
    for (int t = 1; t <= T; ++t) {
    	cin >> s + 1 >> d, n = strlen(s + 1);
    	for (int i = 1; i <= n; ++i) s[i] -= '0', pre[i] = add(10 * pre[i - 1] % d, s[i] % d, d);
    	q = d;
    	int c2 = 0, c5 = 0, p = 1;
    	while (!(q & 1)) q >>= 1, p <<= 1, ++c2;
    	while (!(q % 5)) q /= 5, p *= 5, ++c5;
    	int c = max(max(c2, c5), 1);
    	int tmp; exgcd(10, q, inv, tmp), inv = sub(inv % q, 0, q);
    	pw1[0] = pw2[0] = 1;
    	for (int i = 1; i <= n; ++i) pw1[i] = 10 * pw1[i - 1] % d, pw2[i] = (ll)inv * pw2[i - 1] % q;
    	f[0][0] = 0, f[0][1] = 1;
    	memset(g, 0, sizeof(g));
    	int sum = 0;
    	if (c <= 1) g[0][1] = sum = 1;
    	for (int i = 1; i <= n; ++i) {
    		f[i][0] = f[i][1] = 0;
    		for (int j = max(i - c + 2, 1); j <= i; ++j) {
    			int v = sub(pre[i], (ll)pre[j - 1] * pw1[i - j + 1] % d, d);
    			if (!v) cadd(f[i][1], add(f[j - 1][0], f[j - 1][1], MOD), MOD);
    			else cadd(f[i][0], f[j - 1][1], MOD);
    		}
    		int x = (ll)pre[i] * pw2[i] % q;
    		if (!(pre[i] % p)) {
    			cadd(f[i][1], add(g[x][0], g[x][1], MOD), MOD);
    			cadd(f[i][0], sub(sum, g[x][1], MOD), MOD);
    		} else cadd(f[i][0], sum, MOD);
    		if (i - c + 1 >= 0) {
    			x = (ll)pre[i - c + 1] * pw2[i - c + 1] % q;
    			cadd(g[x][0], f[i - c + 1][0], MOD), cadd(g[x][1], f[i - c + 1][1], MOD);
    			cadd(sum, f[i - c + 1][1], MOD);
    		}
    	}
    	cout << "Case #" << t << ": " << add(f[n][0], f[n][1], MOD) << '\n';
    }
    return 0;
}
```
