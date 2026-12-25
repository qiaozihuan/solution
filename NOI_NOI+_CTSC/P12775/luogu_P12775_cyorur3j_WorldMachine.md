限制非常的宽松，不妨先加强到只使用 $0$ 和 $1$。

首先考虑怎么求 $01$ 串的[本质不同子序列个数](https://www.luogu.com.cn/problem/U205150)，设 $f_{i,0/1}$ 表示考虑了 $[1,i]$ 这段前缀，子序列最后一位为 $0/1$ 的方案数（包含空串），有转移：
$$
f_{i,j}=\left\{\begin{aligned}
&f_{i-1,0}+f_{i-1,1}&s_i=j\\
&f_{i-1,j}&\text{otherwise}
\end{aligned}\right.
$$
最后答案为 $f_{n,0}+f_{n,1}-1$（空串计算了两次）。

考虑这个过程是在干什么：每次操作会将一个数加到另一个数上面，这不是**更相减损**的逆过程嘛！

那么考虑倒推，初始状态为 $f_0=f_1=1$，最后的状态为 $f_0+f_1=n+1$，如果确定了最后的 $f_1$ 且满足 $f_1\perp n+1$，那么整个 $s$ 长什么样就可以倒推出来。

合法的 $f_1$ 不少，每次随机一个然后检验即可。当然 $s$ 不能太长，超限了就直接 `break` 掉看下一个。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int lim = 130;
signed main() {
	ios::sync_with_stdio(0), cin.tie(0);
	int T, k; char a[lim + 5] = {}; mt19937_64 rnd(random_device{}());
	auto Rand = [&](int l, int r) { return rnd() % (r - l + 1) + l; };
	cin >> T; while (T--) {
		cin >> k, k++;
		while (1) {
			int x = Rand((k + lim - 1) / lim, k - 1);
			if (__gcd(x, k) > 1) continue;
			int f0 = k - x, f1 = x, len = 0;
			while (len <= lim && (f0 > 1 || f1 > 1)) {
				if (f0 > f1) a[len++] = '0', f0 -= f1;
				else a[len++] = '1', f1 -= f0;
			}
			if (len > lim) continue;
			a[len] = '\0', puts(a); break;
		}
	}
}
```

有一个稍微更有道理的做法：$s$ 的长度会超限，仅当出现了一个 $f$ 比另一个 $f$ 大很多倍的情况，这样会出现一段很长的 $0/1$ 连续段。

考虑黄金比例 $\phi=\dfrac{\sqrt5-1}{2}$，其满足 $\dfrac{1}{\phi}=\dfrac{\phi}{1-\phi}$，对于 $x=\phi n$，每减一次后会得到一个相似的结构，同时 $f_0$ 和 $f_1$ 大小对换，不会出现很长的 $0/1$ 连续段，因此限定随机范围在 $[(1-\phi)n,\phi n]$ 之间即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int lim = 130; constexpr double phi = 0.618033;
signed main() {
	ios::sync_with_stdio(0), cin.tie(0);
	int T, k; char a[lim + 5] = {}; mt19937_64 rnd(random_device{}());
	auto Rand = [&](int l, int r) { return rnd() % (r - l + 1) + l; };
	cin >> T; while (T--) {
		cin >> k, k++;
		while (1) {
			int x = k > 10 ? Rand((1 - phi) * k, phi * k + 1) : Rand(1, k - 1);
			if (__gcd(x, k) > 1) continue;
			int f0 = k - x, f1 = x, len = 0;
			while (len <= lim && (f0 > 1 || f1 > 1)) {
				if (f0 > f1) a[len++] = '0', f0 -= f1;
				else a[len++] = '1', f1 -= f0;
			}
			if (len > lim) continue;
			a[len] = '\0', puts(a); break;
		}
	}
}
```
