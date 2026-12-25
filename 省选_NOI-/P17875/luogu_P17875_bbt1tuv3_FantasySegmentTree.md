这篇文章作为对 Union_Find 题解的补充。

赛时是 Union_Find 写的，在写出来之前我们队进行了深刻的讨论。Network_Flow 提出了一个深刻的结论。

> 假设有 $n$ 个数，每个数都是 $0$ 或 $1$，只要有一个数取 $0$ 和 $1$ 的概率都是 $\dfrac{1}{2}$，那么最后所有数的异或和取 $0$ 和 $1$ 的概率是相等的。

:::success[证明]
每个数的取值是独立的，考虑其他数的异或和。假设其他数的异或和为 $1$ 的概率为 $p$，那么异或和为 $0$ 的概率就是 $1-p$。这个数取 $0$ 和 $1$ 的概率都是 $\dfrac{1}{2}$，那么最终取 $0$ 的概率就是 $\dfrac{1}{2}p+\dfrac{1}{2}(1-p)=\dfrac{1}{2}$，同理取 $1$ 的概率也是 $\dfrac{1}{2}$。
:::

这个性质之所以深刻，是因为它运用了亦或的自反性质，即两个相同数的异或是 $0$，这也是异或与其他常见位运算不同的一点。有了这个性质，我们就可以将每个数拆成整的部分和零散的部分。

考虑拆位。从高位到低位考虑。当前考虑到第 $i$ 位，设 $f_{j,0/1}$ 表示前 $j$ 个数，第 $i$ 位的异或和为 $0$ 或 $1$ 的概率。初始化为 $f_{0,0}=1,f_{0,1}=0$。有如下转移：
- $2^i \in a_j$：$f_{j,0}=f_{j-1,0}p_{j,0}+f_{j-1,1}p_{j,1}, f_{j,1}=f_{j-1,0}p_{j,1}+f_{j-1,1}p_{j,0}$，其中 $p_{j,0/1}$ 表示第 $j$ 个数在第 $i$ 位取 $0/1$ 的概率。
- $2^i \notin a_j$：此时 $a_j$ 不会对第 $i$ 位的取值产生影响，可以跳过，即 $f_{j,0}=f_{j-1,0},f_{j,1}=f_{j-1,1}$。

接下来统计答案。如果 $i+1\sim \log V$ 位中有任何一位不是全部取满，那么显然第 $i$ 位异或和为 $0$ 和 $1$ 的概率就都是 $\dfrac{1}{2}$ 了，所以要先乘上上面全部取满的概率 $p_{pre}$。然后我们要统计的是在第 $i$ 位没有取满的概率，那么就要扣掉所有当前位为 $1$ 的 $a_j$ 在 $b_j$ 中全部取 $1$ 的概率 $p_{now}$。由于 $0 \sim i-1$ 位每位符合条件的概率都是 $\dfrac{1}{2}$，因此下面 $i$ 位都符合条件的概率就是 $\dfrac{1}{2^i}$。最终第 $i$ 位的贡献为 $p_{pre} \cdot (f_{s} - p_{now}) \cdot \dfrac{1}{2^i}$。每次统计完答案后将 $p_{pre} \gets p_{pre} \cdot p_{now}$ 即可。最后不要忘记加上所有 $b_i$ 都等于 $a_i$ 的概率 $\displaystyle \prod_{i=1}^n\dfrac{1}{a_i+1}$。那么这道题就做完了。

```cpp
#include <iostream>
#define N 200005
#define lim 200000
using namespace std;

typedef long long ll;

const ll mod = 1000000007, inv2 = 500000004;
ll T, n, a[N], f[2], all, pow[N], inv[N];

ll ksm(ll x, int y) {
	ll ans = 1;
	while(y) {
		if(y & 1) ans = ans * x % mod;
		x = x * x % mod, y >>= 1;
	}
	return ans;
}

void solve() {
	all = 1;
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i];
	ll ans = 0;
	for(int i = 30; i >= 0; i--) {
		f[0] = 1, f[1] = 0;
		ll nall = 1, cnt = 0;
		for(int j = 1; j <= n; j++) {
			if(a[j] & (1 << i)) {
				ll p0 = (a[j] - pow[i] + 1 + mod) % mod * ksm(a[j] + 1, mod - 2) % mod, p1 = (mod + 1 - p0) % mod;
				nall = nall * p1 % mod;
				ll t0 = f[0], t1 = f[1];
				cnt ^= 1;
				f[0] = (t0 * p0 % mod + t1 * p1 % mod) % mod;
				f[1] = (t0 * p1 % mod + t1 * p0 % mod) % mod;
			}
		}
		ans = (ans + all * ((f[cnt] + mod - nall) % mod) * inv[i] % mod) % mod;
		all = all * nall % mod;
		for(int j = 1; j <= n; j++) if(a[j] & (1 << i)) a[j] ^= (1 << i);
	}
	ans = (ans + all) % mod;
	cout << ans << "\n";
}

int main() {
	pow[0] = inv[0] = 1;
	for(int i = 1; i <= lim; i++) pow[i] = pow[i - 1] * 2 % mod, inv[i] = inv[i - 1] * inv2 % mod;
	cin >> T;
	while(T--) solve();
	return 0;
}
```
