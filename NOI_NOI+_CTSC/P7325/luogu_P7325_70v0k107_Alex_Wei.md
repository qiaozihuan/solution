- Update on 2025.1.22：修订。

### [P7325 [WC2021] 斐波那契](https://www.luogu.com.cn/problem/P7325)

对任意整数 $m$，普通斐波那契数列在模 $m$ 意义下纯循环，且循环节长度为 $\mathcal{O}(m)$。此外，$f_{p - 1}\perp f_p$。

$F_0 = a$，$F_1 = b$ 的第 $p$ 项 $F_p = af_{p - 1} + bf_p$，独立 $a, b$ 前的系数可得该结果。

首先特判 $a, b = 0$ 的情况。令 $b = -b$，则问题等价于

$$
af_{p - 1} \equiv bf_p\pmod m
$$
自然，我们希望将 $b$ 移到方程左侧，$f_{p - 1}$ 移到方程右侧，这样可以预处理所有 $\frac {f_p}{f_{p - 1}}$ 的值。但是 $m$ 并不是质数，因此需要化简。

- 化简的核心思路是，同余方程 $A \equiv B\pmod m$ 等价于 $\frac A d \equiv \frac B d \pmod {\frac m d}$，其中 $A, B$ 均为代数式，$d \mid A, B, m$。直观理解很显然，感性说明就是 $d$ 在该同余方程中完全没有起到任何作用。

令 $d = \gcd(a, b, m)$，等式两侧同时除以 $d$，得到
$$
a' f_{p - 1} \equiv b' f_p\pmod {m'}
$$
其中 $a' = \frac a d$，$b' = \frac b d$，$m' = \frac m d$。

欲将等式两侧同时除以 $b'$，即保证 $b'$ 在模 $m'$ 下有逆元，则需 $b'\perp m'$。但并不一定满足。

令 $d' = \gcd(b', m')$。根据既约性（$\gcd(a', b', d') = 1$），$d'\perp a'$，因此必然有 $d'\mid f_{p - 1}$，因为方程右侧是 $d'$ 的倍数。因此，
$$
a' \dfrac{f_{p - 1}}{d'} \equiv b'' f_p \pmod{m''}
$$
其中 $b'' = \frac {b'} {d'}$，$m'' = \frac {m'} {d'}$。此时可以将 $b$ 除过去。
$$
a' (b'') ^ {-1}_{m''} \frac{f_{p - 1}}{d'} \equiv  f_p\pmod {m''}
$$
欲将等式两侧同时除以 $\frac{f_{p - 1}}{d'}$，则需 $\frac{f_{p - 1}}{d'} \perp m''$，因为斐波那契数列的性质 $f_p \perp f_{p - 1}$，而等式右侧是 $\gcd(\frac{f_{p - 1}} {d'}, m'')$ 的倍数，所以 $\gcd$ 只能等于 $1$。

以上推导过程说明我们需要枚举 $d, d'$ 和 $p$，并将 $(d, d', f_p(\frac {f_{p - 1}}{d'})_{m''} ^ {-1} \bmod m'')$ 作为三元组塞入 `map`。根据一开始的结论，复杂度是 $m$ 的所有因数的因数和，再乘以 `map` 的 $\log$，无法接受。此时需要利用使得方程有解时这三个变量必须满足的性质降低复杂度。

注意到 $d'\mid f_{p - 1}$ 且 $\frac {f_{p - 1}}{d'} \perp \frac {m'} {d'}$，这说明枚举 $d, p$ 之后，$d'$ 只能等于 $\gcd\left(f_{p - 1}, \frac m d\right)$。时间复杂度变成 $\mathcal{O}(\sigma(m))$ 即 $m$ 的约数和，大约是 $m \log \log m$ 量级（证明见 [ycx's blog](https://www.luogu.com.cn/blog/Chenxiao-Yan/solution-p7325)），总复杂度 $\mathcal{O}((m\log\log m + n) \log m)$。

注意：当 $f_p$ 或 $f_{p - 1}$ 等于 $0$ 时，直接忽略，因为 $f_p$ 和 $f_{p - 1}$ 不可能同时为 $0$（$a, b = 0$ 的情况特判）。

总结一下，我们在化简过程中，假设了 $d$ 和 $d'$ 两个仅与 $a, b, m$ 有关的变量，因此预处理时需要枚举 $d$ 和 $d'$。但根据方程有解时 $d$ 和 $d'$ 所具有的性质，我们得以降低复杂度。这种思想方法（在回答多组询问时，为了解决问题，需要设和询问参数相关的变量，那么在预处理时枚举这些变量的所有情况，即可考虑到给定询问参数的所有情况）是很巧妙的。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int n, m, a, b, f[N * 6];
map <pair <pair <int, int>, int>, int> mp;
void exgcd(int a, int b, int &x, int &y) {
	if(!b) return x = 1, y = 0, void();
	exgcd(b, a % b, y, x), y -= a / b * x;
}
int inv(int x, int p) {return exgcd(x, p, x, *new int), (x % p + p) % p;}
int main() {
	cin >> n >> m, f[1] = 1;
	for(int d = 1; d < m; d++)
		if(m % d == 0) {
			for(int p = 2; ; p++) {
				f[p] = (f[p - 2] + f[p - 1]) % (m / d);
				if(f[p - 1] == 0 && f[p] == 1) break;
				if(!f[p - 1] || !f[p]) continue;
				int dd = __gcd(f[p - 1], m / d);
				int val = 1ll * f[p] * inv(f[p - 1] / dd, m / d / dd) % (m / d / dd);
				auto it = make_pair(make_pair(d, dd), val);
				if(mp.find(it) == mp.end()) mp[make_pair(make_pair(d, dd), val)] = p;
			}
		}
	for(int i = 1; i <= n; i++) {
		cin >> a >> b;
		if(a == 0) {puts("0"); continue;}
		if(b == 0) {puts("1"); continue;}
		b = (m - b) % m;
		int d = __gcd(a, gcd(b, m));
		int dd = __gcd(b / d, m / d);
		int val = 1ll * a / d * inv(b / d / dd, m / d / dd) % (m / d / dd);
		auto it = mp.find(make_pair(make_pair(d, dd), val));
		if(it == mp.end()) puts("-1");
		else cout << it -> second << "\n";
	}
	return 0;
}
```
