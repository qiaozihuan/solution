怎么没人写线性的正解！！

## Solution

大家应该已经知道 $\mathcal O(n\log n)$ 做法怎么做了，做法大致是，将计数维和值域维互换，将值域压在一个 ull 里面。

考虑分治，每次合并两个区间。朴素的合并是记录 $l_i,r_i$ 表示 $i$ 这位左边连续 $1$ 的个数和右边连续 $1$ 的个数。仍然将计数维和值域维互换，合并时的加法是好处理的，但是合并时对答案有一个 $\sum r_il'_i$ 的贡献，这个就乘法分配率枚举两边的二进制位 $\mathcal O(\log^2n)$ 算。复杂度是 $T(n)=2T(n/2)+\mathcal O(\log^2n)=\mathcal O(n)$。

不过分治空间是 $\mathcal O(n)$ 的，我们需要找到空间更小的做法。可以二进制分组，就是维护一个栈，里面的连续段长度都是 $2$ 的幂次，每次加入连续段后一直合并长度相同的连续段。复杂度仍然是线性，而且由于此时合并的长度都是 $2$ 的幂次，代码实现也可以进行一些简化。

时间复杂度 $\mathcal O(n)$，空间复杂度 $\mathcal O(\log^2n)$。但是跑得没有 $\mathcal O(n\log n)$ 快。:(

## Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define CUP(i, l, r) for (int i = (l); i < (r); ++ i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define memc(x, y) memcpy((x), (y), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
#define ctz(x) __builtin_ctz(x)
#define clz(x) __builtin_clz(x)
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef unsigned long long u64;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	struct data { u64 l[32], r[32]; };
	int n, t, h[N]; u64 rs; data d, c[32];
	void mrg(data &a, data &b, int m) {
		REP(i, 0, m) REP(j, 0, m)
			rs += (a.r[i] & b.l[j]) << (i + j);
		u64 s1 = a.l[m], s2 = b.r[m];
		REP(i, 0, m) {
			a.l[i] = (s1 & b.l[i]) | (~s1 & a.l[i]);
			a.r[i] = (s2 & a.r[i]) | (~s2 & b.r[i]);
			b.l[i] = b.r[i] = 0;
		}
		a.l[m + 1] = a.l[m] & s1, a.l[m] ^= s1;
		a.r[m + 1] = a.r[m] & s2, a.r[m] ^= s2;
	}
	int main() {
		READ::init(n);
		REP(i, 1, n) {
			h[++ t] = 0, c[t].l[0] = c[t].r[0] = ~READ::read(), rs += c[t].l[0];
			while (t > 1 && h[t] == h[t - 1])
				mrg(c[t - 1], c[t], h[t]), t --, h[t] ++;
		}
		while (t > 1) mrg(c[t - 1], c[t], h[t - 1]), t --;
		cout << -rs - (LL)n * (n + 1) / 2 << '\n';
		return 0;
	}
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
