## Solution

结合题目的不降性质可以发现，$j_i+1$ 是第一个满足 $x_j>x_i+k$ 的位置。

连边 $(j_i+1)\to i$，形成了一棵以 $n+1$ 为根的树。对于 $p\to q$，限制为以下两个：
- $x_p>x_q+k$；
- $x_{p-1}\le x_q+k$。

令 $d_i$ 为 $i$ 的深度，可以发现 $d_1\le d_2\le\cdots\le d_n$，归纳证明不难。我们令 $x_i=k\times(d_1-d_i)$ 即可满足第一个限制。

考虑第二个限制，我们需要微调一下，设给 $x_i$ 加上 $t_i$。首先对于 $p\to q$，要有 $t_p\ge t_q$，且 $\forall u\in[q+1,p),t_i\le t_q$。

可以发现一种方式是遍历树是从大到小遍历儿子，设 $u$ 是第 $b_i$ 个被遍历到的点，令 $t_u=n-b_i$。不难发现对于 $p\to q$，遍历到 $q$ 时，$[q+1,p)$ 里面的点都没有遍历过，满足条件。

由于 $t_i\in[0,n)$，可以任意选择一个 $\ge n$ 的 $k$。代码里选择了 $k=n$。

## Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	LL n, ct, k, fa[N], d[N], dfn[N];
	vector<int> G[N];
	void dfs(int x) {
		dfn[x] = ct --, sort(ALL(G[x]), greater<int>());
		for (int y : G[x])
			d[y] = d[x] + 1, dfs(y);
	}
	int main() {
		cin >> n;
		REP(i, 1, n) cin >> fa[i], G[fa[i] + 1].pb(i);
		ct = n + 1, dfs(n + 1), k = n;
		cout << k << '\n';
		REP(i, 1, n)
			cout << k * (d[1] - d[i]) + dfn[i] << '\n';
		return 0;
	}
}
```
