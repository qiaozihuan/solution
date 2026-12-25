宝宝莫反。

考虑一个序列 $\{a_n\}$ 的权值，小力莫反：

$$
\begin{aligned}
f(\{a_n\})&=\sum_{b_1=1}^{a_1}\cdots\sum_{b_n=1}^{a_n} [\gcd(\{b_n\})=1]\\&=\sum_{b_1=1}^{a_1}\cdots\sum_{b_n=1}^{a_n} \sum_{d \mid b_1 \wedge \cdots \wedge d \mid b_n} \mu(d)\\&= \sum_{d=1} \mu(d)\prod_{i=1}^n \left\lfloor \frac{a_i}{d}\right\rfloor.
\end{aligned}
$$

设值域为 $m$，那么暴力枚举 $d$ 计算每个区间的权值，于是得到一个 $O(n^2m)$ 做法。

注意到表达式中包含除法下取整，于是考虑整除分块。在枚举 $d$ 的过程中，对于每个 $i$，$\lfloor\frac{a_i}{d}\rfloor$ 的值至多变化 $O(\sqrt{m})$ 次，于是记录一共 $O(n\sqrt{m})$ 次变化时间戳，然后用一个数据结构维护序列，需要支持单点修改查询所有区间乘积之和。选用线段树，考虑一次修改 $(i,k)$ 表示把第 $i$ 个位置的值改为 $k$，显然只对包含 $i$ 的区间有贡献，于是我们求出以 $i-1$ 结尾的前缀的所有后缀积之和，以及以 $i+1$ 结尾的所有后缀的前缀积之和，可以简单计算贡献。然后做完了，复杂度 $O(m+n\sqrt{m}\log n)$，跑的奇慢无比，于是设一个阈值 $S$，如果一个时刻 $d$ 需要的单点修改次数大于 $S$ 那么暴力重构线段树，取 $S=5000$ 左右大概就已经能跑过。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 7e4 + 10;
const ull MOD = 998244353;

int m = 7e4, prime[N], ptot, mu[N]; bool is[N];
void Sieve() {
	mu[1] = 1;
	for (int i = 2; i <= m; i ++) {
		if (!is[i]) { prime[++ ptot] = i; mu[i] = MOD - 1; }
		mu[i] %= MOD;
		for (int j = 1; j <= ptot && i * prime[j] <= m; j ++) {
			is[i * prime[j]] = 1; mu[i * prime[j]] = MOD - mu[i];
			if (i % prime[j] == 0) { mu[i * prime[j]] = MOD; break; }
		}
	} 
	return ;
}

int n, A[N];
vector<int> vec[N];

namespace DS {
ull val[N], Ans = 0;
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
struct Node { ull prod, psum, ssum; } tr[N << 2];
const Node operator+(const Node a, const Node b) {
	return {a.prod * b.prod % MOD, (a.psum + b.psum * a.prod) % MOD, (b.ssum + a.ssum * b.prod) % MOD};
}
void build(int p, int l, int r) {
	if (l == r) { tr[p] = {val[l], val[l], val[l]}; Ans = (Ans + val[l]) % MOD; return ; }
	int mid = (l + r) >> 1;
	build(ls(p), l, mid); build(rs(p), mid + 1, r); 
	Ans = (Ans + tr[ls(p)].ssum * tr[rs(p)].psum % MOD) % MOD;
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
Node query(int p, int l, int r, int x, int y) {
	if (x > r || y < l) return (Node){1, 0, 0};
	if (x <= l && y >= r) return tr[p];
	int mid = (l + r) >> 1;
	return query(ls(p), l, mid, x, y) + query(rs(p), mid + 1, r, x, y);
}
void update(int p, int l, int r, int x, ull k) {
	if (x > r || x < l) return ;
	if (l == r) { tr[p] = {k, k, k}; return ; }
	int mid = (l + r) >> 1;
	update(ls(p), l, mid, x, k); update(rs(p), mid + 1, r, x, k);
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
void update(int u, ull k) {
	Node lft = query(1, 1, n, 1, u - 1), rgt = query(1, 1, n, u + 1, n);
	Ans = (Ans + (lft.ssum + 1) * (rgt.psum + 1) % MOD * (k + MOD - val[u]) % MOD) % MOD;
	val[u] = k; update(1, 1, n, u, k); return ;
}
ull query() { return Ans; }

}

int main() {
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n; Sieve(); ull Ans = 0;
	for (int i = 1; i <= n; i ++) {
		cin >> A[i]; vec[A[i] + 1].push_back(i);
		for (int l = 1, r; l <= A[i]; l = r + 1) {
			r = A[i] / (A[i] / l); vec[l].push_back(i);
		}
	}
	int S = 5000;
	for (int i = 1; i <= m; i ++) {
		if ((int)vec[i].size() >= S) {
			for (int x : vec[i]) DS::val[x] = A[x] / i;
			DS::Ans = 0; DS::build(1, 1, n);
		} else {
			for (int x : vec[i]) DS::update(x, A[x] / i);
		} Ans = (Ans + mu[i] * DS::query() % MOD) % MOD;
	} cout << Ans << "\n";
	return 0;
}
```
