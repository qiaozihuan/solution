**考察：组合转化。**

有趣的做法。

如果钦定了 $col_u = 1$，那么容易得出 $c_u$ 的方案数为：

$$
\sum_{v \isin \text{son}(u)}[col_v = 1]
$$

也就是 $col = 1$ 的儿子个数。

现在钦定了 $col_0 = 1$，求 $c$ 的全局计数。

由于是求和，每个儿子给父亲的贡献总是互不影响的。

为了方便理解，我们设 $f_u$ 为 $col_u = 1$ 时，只考虑子树内 $c$ 的方案数。则有：

$$
f_u = \sum_{v \isin \text{son}(u)}\left(f_v \cdot \prod\deg\right)
$$

你发现钦定是“嵌套”的。从点 $0$ 这样一路钦定下去，钦定会形成 $0 \to \text{leaf}$ 的若干路径。而路径外的点不在钦定范围内，$c$ 是任意的。

于是我们对每个 $\text{leaf}$ 可以维护出 $mul_{\text{leaf}}$ 表示删除 $0 \to \text{leaf}$ 路径后的全局 $|\text{son}(u)|$ 之积。

然后根据叶子颜色相加就得到了最终答案，至于 flip 操作，可以理解为把一些 $mul$ 的系数 flip，上线段树即可。

时空复杂度都是 $\Theta(N \log N)$ 的。

::::success[代码]
``` cpp line-numbers
#include <bits/stdc++.h>

// #define MSOD
using namespace std;
using ll = long long;

const int N = 2e5 + 5;
const ll M = 1000002022;

int n, m;
ll deg[N];
ll mul[N], B[N];
basic_string<int> g[N];
struct SGT {
	#define ls (p << 1)
	#define rs (p << 1 | 1)
	#define mid ((pl + pr) >> 1)
	bool flp[N << 2];
	ll ans[N << 2], sm[N << 2];
	void build(int p, int pl, int pr) {
		if(pl == pr) {
			sm[p] = mul[pl];
			ans[p] = mul[pl] * B[pl];
			return;
		}
		build(ls, pl, mid), build(rs, mid + 1, pr);
		sm[p] = (sm[ls] + sm[rs]) % M, ans[p] = (ans[ls] + ans[rs]) % M;
		return;
	}
	void push(int p) {
		if(flp[p]) {
			flp[ls] = !flp[ls], flp[rs] = !flp[rs];
			ans[ls] = (sm[ls] - ans[ls] + M) % M;
			ans[rs] = (sm[rs] - ans[rs] + M) % M;
			flp[p] = false;
		}
		return;
	}
	void upd(int p, int pl, int pr, int l, int r) {
		if(l <= pl && pr <= r) {
			flp[p] = !flp[p];
			ans[p] = (sm[p] - ans[p] + M) % M;
			return;
		}
		push(p);
		if(l <= mid) upd(ls, pl, mid, l, r);
		if(r > mid) upd(rs, mid + 1, pr, l, r);
		sm[p] = (sm[ls] + sm[rs]) % M, ans[p] = (ans[ls] + ans[rs]) % M;
		return;
	}
} T;
void dfs(int u) {
	deg[u] = 1;
	if(u >= n) return;
	int cd = 0;
	for(auto v : g[u]) {
		dfs(v);
		cd ++;
		deg[u] *= deg[v], deg[u] %= M;
	}
	deg[u] *= cd, deg[u] %= M;
	return;
}
void dfs1(int u) {
	ll pre = 1, suf = 1;
	for(auto v : g[u]) mul[v] = mul[u] * pre % M, pre = pre * deg[v] % M;
	reverse(begin(g[u]), end(g[u]));
	for(auto v : g[u]) mul[v] = mul[v] * suf % M, suf = suf * deg[v] % M;
	for(auto v : g[u]) dfs1(v);
	return;
}
void init(int N, int M, vector<int> P, vector<int> A) {
	n = N, m = M;
	for(int i = 1 ; i < n + m ; i ++) g[P[i]] += i;
	fill(mul, mul + n + m + 1, 1);
	dfs(0), dfs1(0);
	for(int i = n ; i < n + m ; i ++) B[i] = A[i - n];
	T.build(1, n, n + m - 1);
	return;
}
int count_ways(int l, int r) {
	T.upd(1, n, n + m - 1, l, r);
	return T.ans[1];
}
// int main() {
	// int N, M, Q;
	// cin>>N>>M>>Q;
	// vector<int> P(N + M, 0), A(M);
	// for(int i = 0 ; i < N + M ; i ++) cin>>P[i];
	// for(int i = 0 ; i < M ; i ++) cin>>A[i];
	// init(N, M, P, A);
	// while(Q --) {
		// int l, r;
		// cin>>l>>r;
		// cout<<count_ways(l, r)<<endl;
	// }
	// return 0;
// }
```
::::
