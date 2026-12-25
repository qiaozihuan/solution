## 题目大意
0-1 背包，物品数量 $\le10^6$，背包容量 $\le10^5$，物品重量 $\le300$。

## 思路
回顾 0-1 背包的朴素做法，可以做到 $\mathcal O(nk)$ 的时间复杂度，显然无法通过。

对比发现本题与朴素 0-1 背包问题的区别在于物品重量较小，考虑怎么利用这一点。  
不难想到，将重量相同的物品都分为一类，最多 $300$ 类，同类物品中只选一定数量的物品时，必定是选价值最高的那些，于是每类物品再按价值从大到小排序。

有了分类的思路后重新设计 DP：设 $f_{i,j}$ 表示仅考虑重量 $\le i$ 的物品，容量为 $j$ 的背包所能达到的最大总价值。  
考虑转移：设 $sz_i$ 表示重量为 $i$ 的物品的数量，$a_{i,j}$ 表示重量为 $i$ 的物品中前 $j$ 大价值和的，由上述分析有如下状态转移方程：  
$$
f_{i,j}=\max_{0\le k\le sz_i}f_{i-1,j-ik}+a_{i,k}
$$
。

现在其时间复杂度为 $\mathcal O(k(n+s))$，看上去并没有什么变化，实际上其已经显露出了一些性质——

将上面的转移改写：  
$$
f_{i,j}=\max_{0\le k\le j,\ k\equiv j\pmod i}w_i(k,j)\\
w_i(k,j)=f_{i-1,k}+a_{i,\min(\frac{j-k}i,sz_i)}
$$
。  
然后我们惊喜地发现这个函数 $w_i$ 是满足四边形不等式的！因为 $\forall k<j,\ a_{i,k}-a_{i,k-1}\ge a_{i,j}-a_{i,j-1}$（感性理解一下？）。

于是时间复杂度就可以优化到 $\mathcal O((ks+n)\log n)$ 了。

## 做法
从小到大枚举重量，将该重量的物品按价值从大到小排序，做前缀和，再枚举对该重量取模的结果，对这个同余类做决策单调性优化 DP。

至于决策单调性优化 DP 的做法不唯一，在此推荐一下[简易版 LARSCH 算法](https://www.luogu.com.cn/article/vqf42hah)。

:::success[参考代码]
```cpp line-numbers
#include <bits/stdc++.h>
namespace xuan_never {
using namespace std;
// #define int long long
typedef long long ll;
typedef pair<int, ll> pil;
#define fi first
#define se second
const int maxn = 1e6 + 3, maxm = 1e5 + 3e2 + 6, maxw = 3e2 + 3;
int n, m;
vector<ll> a[maxw];
ll f[maxw][maxm];
int b, w, mo, p[maxm];
inline void upd(int i, int j) {
	if (j > i) return;
	ll t = f[b - 1][mo + j * w] + (i == j ? 0 : a[w][min(i - j, (int)a[w].size()) - 1]);
	if (t > f[b][mo + i * w])
		f[b][mo + i * w] = t, p[i] = j;
}
void solve(int l, int r) {
	if (r - l <= 1) {
		f[b][mo + r * w] = max(f[b][mo + r * w], f[b - 1][mo + r * w]);
		return;
	}
	int mid = l + r >> 1;
	for (int i = p[l]; i <= p[r]; ++i)
		upd(mid, i);
	solve(l, mid);
	for (int i = l + 1; i <= mid; ++i)
		upd(r, i);
	solve(mid, r);
}
void init() {}
void mian() {
	init();
	cin >> n >> m;
	for (int i = 1, v; i <= n; ++i)
		cin >> w >> v,
		a[w].emplace_back(v);
	for (w = 1; w < maxw; ++w) if (!a[w].empty()) {
		sort(a[w].begin(), a[w].end(), greater<ll>());
		for (int i = 1; i < a[w].size(); ++i)
			a[w][i] += a[w][i - 1];
		++b;
		int l = (m + w - 1) / w;
		for (mo = 0; mo < w; ++mo) {
			for (int i = mo; i <= m; i += w)
				f[b][i] = -1e18;
			p[0] = p[l] = 0,
			upd(0, 0), upd(l, 0),
			solve(0, l);
		}
	}
	for (int i = 1; i <= m; ++i)
		cout << f[b][i] << ' '; cout << '\n';
}
#undef int
} using namespace xuan_never;
int main() {
	cin.tie(nullptr)->sync_with_stdio(false), cout.tie(nullptr);
//	init();
	int T = 1;
//	cin >> T;
	while (T--) mian();
	return 0;
}
```
:::
