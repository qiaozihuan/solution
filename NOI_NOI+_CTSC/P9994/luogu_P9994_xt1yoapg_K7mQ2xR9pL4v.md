我爱根号科技！

设阈值 $v = \sqrt n$。

对每个 $x_i$ 出现的次数 $cnt_{x_i}$ 分类讨论：

- $cnt_{x_i} < v$

> 这种情况直接暴力改 $x_i \gets x_i^2 \bmod mod$ 即可，然后再改一改对应 $y$ 坐标的 $sum$ 值，修改一次复杂度 $O(\sqrt n)$。

- $cnt_{x_i} \geq v$

> 这种情况发现 $cnt_{x_i} \geq v$ 的总数最多也就 $v$ 个（最坏情况 $cnt_{x_i} = v$ 时因为 $v^2 = n$ 故最坏有 $v$ 个），直接对于这一列打一个指数 $\times 2$ 的标记即可（$a^{b^2} = a^{b\times2}$），注意指数的取模是模的 $mod-1$。  
因为打标记的个数 $\leq v$，所以当操作二的时候暴力算也是 $\sqrt n$ 个，不过快速幂得加个 $\log$。

总体复杂度大约是 $O(n\sqrt n \log n)$ 的，可以通过。

但是发现 $v=\sqrt n$ 卡常，$v=5000$ 可以接受。

```cpp
const int mod = 1e9 + 7;
inline int ksm(register int a,register int b) {
	register int res = 1;
	while (b) {
		if (b & 1) res = 1LL * res * a % mod;
		b >>= 1;
		a = 1LL * a * a % mod;
	}
	return res;
}
const int N = 1e6+10,v=5000;
long long sum[N];int power[N], sx[N], sy[N], val[N], in[N];
vector<int> idx[N], idy[N];
signed main() {
	int n,m;read(n,m);
	for (register int i = 1; i <= n; ++i) {
	    read(sx[i],sy[i],val[i]);
		idx[sx[i]].emplace_back(i);
		if (idx[sx[i]].size() >= v) in[sx[i]] = 1;
		power[i] = 1;
	}
	for (register int i = 1; i <= n; ++i) {
		if (in[sx[i]] == 0) {
		    sum[sy[i]] = (sum[sy[i]] + val[i]);
		}
		else idy[sy[i]].emplace_back(i);
	}
	while (m--) {
		int opt, x, y;read(opt);
		if (opt == 1) {
		    read(x);
			if (in[x] == 1) {
				(power[x] <<= 1); if (power[x] > mod-1) power[x] -= mod-1;
			} else {
				for (int i : idx[x]) {
					sum[sy[i]] -= val[i];
					val[i] = val[i] * 1LL * val[i] % mod;
					sum[sy[i]] = (val[i] + sum[sy[i]]);
				}
			}
		} else {read(y);
			long long ans = sum[y];
			for (int i : idy[y]) {
				ans = (ans + ksm(val[i], power[sx[i]]));
				//if (ans > mod) ans -= mod;
			}
			println(ans%mod);
		}
	}
	return 0;
}
```
