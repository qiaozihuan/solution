最近咋这么多反射原理的，如果你想练习这种技巧，不妨试试：[P17856 [LBA-OI R6 D] 奶龙游戏](https://www.luogu.com.cn/problem/P17856) 和 [P3266 [JLOI2015] 骗我呢](https://www.luogu.com.cn/problem/P3266)（这个挺难的）。

# Solution

像这种数据量及其猎奇的，无非就 $\mathcal{O}(n)$ 的 dp 和反射原理了。

发现 DP 能想到滚木个转移，我们不妨往反射上靠。

反射原理嘛，首先要有两个操作，这两个操作还要满足偏序关系，由于要记录最终结果，我们对着产生的结果思考。

发现，对于一个末状态 $b_i \neq i$ 的点（A 类点），她肯定被后面的数 $j$（B 类点）交换过位置，且 $b_j = j$，往反射原理上思考，是否意味着任意前缀 A 类点个数 $cnt1$ 不少于前缀 B 类点个数 $cnt2$ 呢。

但这只是个必要条件，事实上，我们发现，B 类点是可以自己配对的，例如 $a_3=5$ 且 $a_5=3$，进行过后变成 $a_3=3$，$a_5=5$，产生了两个 B 类点。不仅如此，一个 B 类点也可以一直保持 $a_i=i$ 的状态，作为一个滚木。

这时候我们要对 B 类点分类了，一种是必须配，一种是可以配，则必须配有 $a$ 个，可以配有 $d=n-2\times a$ 个。

则任意前缀下，一定满足：A 类点个数 $cnt1$ 不少于前缀 B 类点必须配个数 $cnt2-2\times d$。

由此，我们得到了反射原理的偏序条件，则问题变为 $(0,k)$ 到 $(a,n-a)$ 路线不超过后 $y=x+2d+1$ 的方案数。

最后，对于两类点，我们只分配了位置，没有分配数值，B 类点无需分配数值，A 类点乘个错排即可。



::::success[CODE]
```cpp
/*
嘛嘛，一道计数呐
是不是要不合法的呢
应该是组合数或者O(1)的DP
反正k是没用的，暴力28分   不对。k至关重要
哈哈哈哈哈哈哈我太厉害了居然n-k>=8都不会，看来只有16分了


11:33
wkwk我知道了
对于一个ai=i的有可能是前面ai!=i(k个)换来的，如果是k个话，那会有n-k的ai=i且n-2*k个不一定的
这些不一定的可以作为ai!=i与另一个ai!=i的互相配对形成两个ai==i或者单纯不动做一个ai==i
任意前缀ai==i - ai!=i<=2*不定
那前缀的要求是(0,k)~(a,n-a)不超过后y=x+2d+1的方案数，a是ai!=i个数
ai!=i还要错排。。。
nice过阳历了！
*/
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,x,y) for(int i=x;i<=y;i++)
#define per(i,x,y) for(int i=x;i>=y;i--)
const int N = 1e7+5;
const int INF = 0x3f3f3f3f;
const int mod = 998244353;
int T, n, k;
int D[N];
int fac[N * 2], infac[N * 2];
int ksm(int a, int b) {
	int res = 1;
	a %= mod;
	while (b) {
		if (b & 1) res = (res * a) % mod;
		a = (a*a) % mod;
		b >>= 1;
	}
	return res;
}
int C(int n, int m) {
	if (n < 0 || m < 0 || n < m) return 0;
	return fac[n] % mod*infac[n - m] % mod*infac[m] % mod;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cout.tie(nullptr);
//	freopen("sorting2.in","r",stdin);
//	freopen("sorting.out","w",stdout);
	D[0] = 1, D[1] = 0, D[2] = 1;
	int koishi = 1e7;
	rep(i, 3, koishi) D[i] = (i - 1) % mod*(D[i - 1] + D[i - 2]) % mod;
	fac[0] = 1;
	rep(i, 1, koishi) fac[i] = i*fac[i - 1] % mod;
	infac[koishi] = ksm(fac[koishi], mod - 2);
	per(i, koishi - 1, 0) infac[i] = infac[i + 1] % mod*(i + 1) % mod;
	cin >> T;
	while (T--) {
		cin >> n >> k;
		int ans = 0;
		rep(a, 0, min(n / 2, n - k)) {
			int d = n - 2 * a;
			if (k > 2 * d) continue;
			int cnt = ((C(n - k, a) % mod - C(n - k, a + 2 * d - k + 1) % mod) % mod + mod) % mod;
			ans = (ans + D[a] % mod*cnt % mod) % mod;
		}
		cout << ans << '\n';
	}
	return 0;
}
```
::::
