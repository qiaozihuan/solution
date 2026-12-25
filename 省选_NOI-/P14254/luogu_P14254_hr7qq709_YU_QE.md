### 前言

我是赛后补题的，说句大实话，我在看题解后，这道题还是卡了我很久，他们的题解分类讨论的地方我没看懂（可能是我太弱了），这里我写一个比较直观的计数方法。（我的好朋友 @[xs_xiao_jie_sx](luogu://user/702117) 提供的思路，感谢他对我这道题的指导！）

---

题意大概是选出 $k$ 个节点，排成一个序列。但是要保证两个条件：第一，序列的节点深度非降。第二，每一个结点 $b_i$ $(i=1,2,\dots,k)$ 分裂成 $k + 1$ 个子树。（即将 $b_i$ 与父节点的连边删除，单独成为一个子树），然后保证 $b_1$ 子树每个节点在原树中深度是其他子树所有深度的交集（交集，即每个子树共同出现的深度）。

我们可以模拟题目中任意一个样例（你可以假定 $k = 2$），发现无论怎么选取节点，答案都在同一层节点。所以，我们提出一个大胆的假设：*序列的节点必须都在同一层*。

这里，我们大胆预测这个假设是对的（这里就不必证明了，很好证）。现在，我们分类讨论。设 $d_i$ 为以 $i$ 为根的子树可到达的最大深度。$S_i$ 为 $d_i$ 相同、且层数相同的节点数（包括 $i$），$T_i$ 为 大于 $d_i$，且层数相同的节点数。

- 我们发现当所有比 $d_{b_1}$ 大的子树都单独成为一个子树时，这里是单独成为一个情况的。但是，这样必须要 $T_i = k - 1$，如果不是等于 $k - 1$，交集必然不是 $b_1$。所以答案为 $S_{b_1} \times (k - 1)!$（即我们从相同 $d_i$ 中选一个节点为 $b_1$，剩下的就全排列）。
  
- 接下来，我们选择一个节点为 $b_1$，所以还有剩下 $S_i - 1$ 个节点， $T_i$ 个节点可以选择。我们枚举 $i = 2 \dots \min(S_i,k)$（为什么 $i \ne 1$ 呢？在第一种情况中已经处理了 $i = 1$），表示在 $S_i$ 中选择 $i$ 个节点，所以方案数为 $p = \dbinom{i}{S_i}$。于是再选择 $k - i$ 个节点在 $T_i$ 中，所以选择的方案数为 $q = \dbinom{k - i}{T_i}$。另外，我们还要在选择的 $i$ 个节点中的一个节点作为 $b_1$，有 $i$ 个选择。于是，剩下选出的 $k - 1$ 个可以全排列。得出答案：$p \times q \times i \times (k -1)!$

有一个非常注意的点：$\dbinom{n}{m}$，如果 $n > m$，那么这个方案就不可能了，答案就是 $0$。思考，$S_i$ 和 $T_i$ 怎么求，很简单，我们把所有同一个深度的节点的 $d_i$ 放在一起，排个序。最后离散化，前缀和前面的节点，这个前缀和就是小于等于 $d_i$ 的节点数，$T_i$ 就等于同层节点数减去前缀和。

```cpp
#include <bits/stdc++.h>

typedef long long ll;
constexpr int N = 1e6 + 10;
constexpr int mod = 998244353;

using namespace std;

int n, k; 
int idx[N], cnt;
vector<int> g[N]; 
vector<int> node[N];
ll fac[N], inv[N];
int fa[N];
int dep[N], maxDep[N];
ll ans = 0;

ll fast_pow(ll x, ll y, ll z) {
	ll res = 1 % z;
	while (y > 0) {
		if (y & 1) res = (res * x) % z;
		x = (x * x) % z;
		y >>= 1;
	}
	return res % z;
}

void dfs(int x) {
	dep[x] = dep[fa[x]] + 1; 
	maxDep[x] = dep[x];
	for (const auto &y : g[x]) {
		dfs(y);
		maxDep[x] = max(maxDep[x], maxDep[y]);
	} 
}

void init() {
	int x = 1e6;
	fac[0] = inv[0] = 1;
	for (int i = 1; i <= x; ++i) {
		fac[i] = fac[i - 1] * i % mod;
		inv[i] = fast_pow(fac[i], mod - 2, mod); 
	}
}

ll C(ll m, ll n) {
    if (m > n) return 0;
	return fac[n] * inv[n - m] % mod * inv[m] % mod;
}

void Debug() {}

int main() {
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	cin >> n >> k;
	for (int i = 1; i < n; ++i) {
		cin >> fa[i + 1];
		g[fa[i + 1]].push_back(i + 1);
	}
	init();
	dfs(1); 
	
	int maxx = 0;
	for (int i = 1; i < n; ++i) {
		node[dep[i + 1]].push_back(maxDep[i + 1]);
		maxx = max(maxx, dep[i + 1]);
	}
	for (int i = 2; i <= maxx; ++i) {
		if (node[i].size() <= k) continue; 
		sort(node[i].begin(), node[i].end());
		cnt = 1;
		int sum = 0, siz = node[i].size();
		idx[1] = 1;
		for (int j = 1; j < siz; ++j) {
			if (node[i][j] != node[i][j - 1]) idx[++cnt] = 0;
			idx[cnt] += 1;
		} 
		for (int j = 1; j <= cnt; ++j) {
			sum += idx[j];
			if (idx[j] < 2) continue;
            if(siz - sum + idx[j] <= k) break;
			if (siz - sum == k - 1) ans = (ans + idx[j] * fac[k - 1] % mod) % mod;
			for (int l = 2; l <= idx[j] && l <= k; ++l) {
				ll t = C(l, idx[j]) * C(k - l, siz - sum) % mod;
				ans = (ans + l * t % mod * fac[k - 1]) % mod;
			}
		}
	}
	cout << ans % mod << '\n';
	return 0;
} 
```
> [Link](https://www.luogu.com.cn/record/242621797)

感谢你用心看完。
