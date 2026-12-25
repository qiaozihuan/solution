前置知识：[BSGS](https://www.luogu.com.cn/problem/P3846)

首先，对于离散对数，有一个和通常意义下的对数类似的性质：$\log ab\equiv\log a+\log b\pmod{p-1}$。如果要求 $\log1\sim \log n$ 的值，可以使用线性筛，这样就只有 $\pi(n)\approx\dfrac{n}{\log n}$ 个素数的离散对数要求。注意此时塞到 BSGS 那个桶里的数的个数 $B$，因为预处理桶时插入的复杂度为 $\mathcal O(B)$，查询总复杂度为 $\mathcal O\left(\dfrac{np}{B\log n}\right)$ 的，$B=\sqrt{\dfrac{np}{\log n}}$ 时有最优复杂度。

然后是该算法的核心所在：先预处理出 $\log1\sim\log(\sqrt p+1)$ 的值，这样可以 $\mathcal O(1)$ 回答出 $\sqrt p+1$ 以内的离散对数值。考虑迭代，设当前要查询 $\log a$ 的值，令 $p=ba+c$，其中 $c=p\bmod a$。发现 $b\le \sqrt{p}$，故 $\log b$ 与 $\log(b+1)$ 的值可以直接得出。

这样转化的好处在于，我们现在得到了两个关于 $\log a$ 的式子：
$$
\left\{
\begin{aligned}
&a=\dfrac{p-c}{b}\Rightarrow\log a\equiv\log(-c)-\log b\equiv\log(-1)+\log c-\log b\\
&a=\dfrac{p+a-c}{b+1}\Rightarrow\log a\equiv\log(a-c)-\log(b+1)
\end{aligned}
\right.
$$
因为有 $\min(c,a-c)\le\dfrac a2$，每次递归都会折半，故单次查询复杂度为 $\mathcal O(\log p)$。

总时间复杂度为 $\mathcal O\left(\dfrac{p^{\frac34}}{\log^{0.5}p}+q\log p\right)$
```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int N = 31630;
int qpow(int a, int b, int p) {
	int c = 1;
	while (b) {
		if (b & 1) c = (ll)c * a % p;
		a = (ll)a * a % p, b >>= 1;
	}
	return c;
}
gp_hash_table<int, int> mp;
int p, g, blk, w;
void init(int g, int P, int B) {
	p = P, blk = B, w = qpow(qpow(g, blk, p), p - 2, p);
	int x = 1;
	for (int i = 0; i < blk; i++) mp[x] = i, x = (ll)x * g % p;
}
int BSGS(int a) {
	int x = a, tot = p / blk;
	for (int i = 0; i <= tot; i++) {
		if (mp.find(x) != mp.end()) return i * blk + mp[x];
		x = (ll)x * w % p;
	}
	return -1;
}
int lg_1, lim, tot, pri[N], lg[N];
bool vis[N];
inline int mod(int x, int p) { return x >= p ? x - p : x; }
void sieve(int n) {
	for (int i = 2; i <= n; i++) {
		if (!vis[i]) pri[++tot] = i, lg[i] = BSGS(i);
		for (int j = 1, k; j <= tot && i * pri[j] <= n; j++) {
			k = pri[j];
			vis[i * k] = 1, lg[i * k] = mod(lg[i] + lg[k], p - 1);
			if (!(i % k)) break;
		}
	}
}
int Log(int a) {
	if (a <= lim) return lg[a];
	int b = p / a, c = p % a;
	if (c < a - c) return mod(mod(lg_1 + Log(c), p - 1) - lg[b] + p - 1, p - 1);
	return mod(Log(a - c) - lg[b + 1] + p - 1, p - 1);
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> p >> g, lim = sqrt(p) + 1;
	init(g, p, sqrt(p * sqrt(p) / log(p)));
	lg_1 = BSGS(p - 1);
	sieve(lim);
	int T, x;
	cin >> T;
	while (T--) cin >> x, cout << Log(x) << '\n';
}
```
