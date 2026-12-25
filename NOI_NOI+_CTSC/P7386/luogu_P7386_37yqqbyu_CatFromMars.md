独立乱搞出来了式子，和题解区不一样，简单记录一下 qwq

不难想到一个简单的 dp：设 $f(i, j)$ 为有 $i$ 个 $0$，$j$ 个 $1$ 的方案数。显然有方程 $f(i, j) = f(i - 1, j - 1) + f(i - 1, j) + 2$，边界条件是 $f(n, 1) = n + 1$。

这个式子怎么处理？$f(i, j) = f(i - 1, j - 1) + f(i - 1, j)$ 和组合数的递推式很像。于是我们考虑将 $+2$ 的部分单独提出来，对两个部分分别推导通项公式。

形式化的说，设 $p(i, j)$ 满足 $p(i, 1) = i + 1$，$p(i, j) = p(i - 1, j) + p(i - 1, j - 1)(j > 1)$。$g(i, j)$ 满足 $g(i, 1) = 0, g(i, j) = g(i - 1, j - 1) + g(i - 1, j) + 2$。$f(i, j) = p(i, j) + g(i, j)$，我们的问题变成分别推导 $p, f$ 的通项公式。

---

对于 $p(i, j)$，默认 $p(i, 0) = 1$，那么完全可以等价与 $p(1, 1) = 2$ 后的递推。这相当于给普通的杨辉三角在 $(1, 1)$ 的位置上 $+1$。我们可以把这两部分的三角分开计算，于是 $p$ 的三角就可以看成正常的杨辉三角和一个向右平移一个单位，向下平移一个单位的杨辉三角相应位置的加和。

这么说比较抽象，举一个例子，$p$ 的三角是这样的：
```
1 2
1 3 2
1 4 5 2
1 5 9 7 2
```

一个普普通通的杨辉三角是这样的
```
1 1
1 2 1
1 3 3 1
1 4 6 4 1
```
而因为我们是在 $(1, 2)$ 这个位置 $+1$，所以我们只考虑这个位置上 $+1$ 构成的三角，长这样
```
0 1
0 1 1
0 1 2 1
0 1 3 3 1
```
两个三角相应位置相加得到 $p(i, j) = {i\choose j} + {i - 1\choose j - 1}$

---
下面推导 $g$ 的。$g(i, j) = g(i - 1, j) + g(i - 1, j - 1) + 2$。结论 $g(i, j) = 2{i\choose (j - 1)} - 2$。我们来证明：

归纳法，$i = 1, j = 1$ 显然 $g(i, j) = 2$ 成立，那么

$g(i, j) = g(i - 1, j) + g(i - 1, j - 1)+ 2\\ = 2({i-1\choose j - 1}+{i - 1\choose j - 2} -2) + 2 = 2{i\choose j - 1} - 2$。也是成立的。

---
于是我们就得到 $f(i, j) = {i\choose j} + {i - 1\choose j - 1} +2{i\choose j - 1}-2$，Lucas 即可。

代码：
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 18888913 + 10;
const int Mod = 18888913;
int fac[N + 10], ifac[N + 10];
ll n, m;
inline ll read() {
	ll k = 0;
	char ch = getchar();
	while(ch < '0' || ch > '9') ch = getchar();
	while(ch >= '0' && ch <= '9') {
		k = (k * 10ll + ch - '0');
		ch = getchar();
	}
	return k;
}
inline int qpow(int n, int m) {
	int res = 1;
	while(m) {
		if(m & 1) res = (ll)(res * n) % Mod;
		n = (ll)((ll)n * (ll)n) % Mod;
		m >>= 1;
	}
	return res;
}
void prep() {
	fac[0] = 1;
	for(int i = 1; i < Mod; ++i)
		fac[i] = (ll)(1ll * fac[i - 1] * i) % Mod;
	// cout << "QWQ" << endl;
	ifac[Mod - 1] = Mod - 1;
	for(int i = Mod - 2; i >= 0; --i)
		ifac[i] = (ll)(1ll * ifac[i + 1] * (i + 1)) % Mod;
}
inline int C(ll n, ll m) {
	if(m > n) return 0;
	else return (ll)(1ll * ((ll)(1ll * fac[n] * ifac[n - m]) % Mod) * ifac[m]) % Mod;
}
inline int lucas(ll n, ll m) {
	if(n < m) return 0;
//	cout << n << ' ' << m << ' ' << C(n % Mod , m % Mod) << endl;
	if(!m) return 1;
//	if(n < Mod && m < Mod) return C(n, m);
	else return (ll)(1ll * C(n % Mod, m % Mod) * lucas(n / Mod, m / Mod)) % Mod;
}

int main() {
	// ios::sync_with_stdio(0);
	// cin.tie(0), cout.tie(0);
	int T; T = read();
	prep();
	// cout << "QWQ" << endl;
	ll ans = 0;
	while(T--) {
		m = read(), n = read();
		if(m > n) continue;
		ll rest = ((2 * lucas(n, m - 1) + lucas(n - 1, m - 1) - 2 + lucas(n, m) + Mod) % Mod);
		ans ^= rest;
		// cout << rest << endl;
	}
	cout << ans << endl;
}
```

一个小小的后记：其实这道题中我是先推 $g$ 再推 $p$ 的，$g$ 的通项我当时是用打表瞪眼法（大雾）感知出来的，因为我当时用 $\dfrac{g(i, j)}{2} = {i\choose j - 1} - 1$ 进行的感知，这个只能说我运气比较好了 qwq，如果不是这么巧合我是看不出来的。$p$ 的通项当时使用奶龙的组合意义乱搞出来的，但是写题解的时候发现当时的想法很唐氏。其实题解里面这个做法似乎也说得不是特别的明白吧……最后 $f$ 式子貌似没有题解写，所以想要发出来 qwq。蒟蒻不太会计数，如果有任何纰漏或者更好的想法欢迎大家评论，爆踩小蒟蒻 qwq
