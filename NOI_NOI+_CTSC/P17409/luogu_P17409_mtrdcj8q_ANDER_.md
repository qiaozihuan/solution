在 [QOJ8232](https://qoj.ac/problem/8232) 接触过这个 trick。

### Hint1

考虑平面图定向的经典 trick，即存在一种定向方法，使得每个点的出度不超过 $5$。

### Hint2

把邻点分为出点和入点，发现两者量级差距较大。考虑对数量少的暴力，数量多的背包，询问时直接合并答案。

### Solution

首先需要知道：

- 对于无向平面图，$|E| \le 3|V| - 6$。

证明需要知道平面欧拉图定理：$|E| - |V| + |F| = 2$。在 $|V| \ge 3$ 时，对于每个面，邻边至少三条。对于每条边，邻面恰有两个。得到 $2|E| \le 3|F|$，带入上式即得原式。

给出关键观察：

- 对无向平面图，存在一种边的定向方法，使得每个点的出度不超过 $5$。

证明相对简单。我们注意到，根据 $|E| \le 3|V| - 6$，至少存在一个点的度数小于等于 $5$。我们删掉这个点极其所有的邻边，并给其邻边定向，剩下的还是平面图，递归构造直到图为空。这个新的图显然每个点出度小于等于 $5$。

因为出度点太少了，我们考虑询问时暴力枚举。对于入度点，考虑设 $f_{u,k}$ 表示对点 $u$，从其出度点中选择 $\sum_{i\isin S}a_i = k$ 的 $S$ 方案数。$g_{u,[\cdot]}$ 为 $f_{u,[\cdot]}$ 的前缀和。

修改时，枚举该点的出点，把背包退掉再把新贡献加进去。顺带维护前缀和。

时间复杂度 $\Theta(nkV + q_1kV + q_2k2^k)$，其中 $k = 5$。

### Code

``` cpp
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 5e3 + 5, V = 5000, M = 998244353;

int n, m, q, q1, q2;
bool ok[N][N];
int d[N], a[N], f[N][N], g[N][N];
vector<int> G[N], G1[N];

void add(int &x, int y) {
	x += y;
	if(x >= M) x -= M;
	return;
}

void TEST() {
	cin>>n>>m>>q1>>q2;
	q = q1 + q2;
	for(int i = 1 ; i <= n ; i ++) {
		int x;
		f[i][0] = g[i][0] = 1;
		cin>>d[i];
		for(int _ = 1 ; _ <= d[i] ; _ ++) cin>>x, G[i].push_back(x);
	}
	for(int i = 1 ; i <= n ; i ++) cin>>a[i];
	for(int _ = 1 ; _ <= n ; _ ++) {
		int u = -1;
		for(int i = 1 ; i <= n ; i ++) if(d[i] <= 5) u = i;
		if(u == -1) continue;
		d[u] = 2e9;
		for(auto v : G[u]) {
			if(!ok[u][v]) G1[u].push_back(v), d[v] --;
			ok[u][v] = ok[v][u] = true;
		}
	}
	for(int u = 1 ; u <= n ; u ++) for(auto v : G1[u]) for(int i = V ; i >= a[u] ; i --) add(f[v][i], f[v][i - a[u]]);
	for(int u = 1 ; u <= n ; u ++) for(int i = 1 ; i <= V ; i ++) g[u][i] = (g[u][i - 1] + f[u][i] >= M ? g[u][i - 1] + f[u][i] - M : g[u][i - 1] + f[u][i]);
	while(q --) {
		int op, u, x;
		cin>>op>>u>>x;
		if(op == 1) {
			for(auto v : G1[u]) for(int i = a[u] ; i <= V ; i ++) if(f[v][i - a[u]]) add(f[v][i], M - f[v][i - a[u]]);
			a[u] = x;
			for(auto v : G1[u]) {
				for(int i = V ; i >= a[u] ; i --) add(f[v][i], f[v][i - a[u]]);
				for(int i = 1 ; i <= V ; i ++) g[v][i] = (g[v][i - 1] + f[v][i] >= M ? g[v][i - 1] + f[v][i] - M : g[v][i - 1] + f[v][i]);	
			}
		} else {
			int U = 1 << G1[u].size();
			ll ans = 0;
			for(int S = 0 ; S < U ; S ++) {
				int sm = 0;
				for(int i = 0 ; i < (int)G1[u].size() ; i ++) if((S >> i) & 1) sm += a[G1[u][i]];
				if(sm <= x) ans = (ans + g[u][x - sm] >= M ? ans + g[u][x - sm] - M : ans + g[u][x - sm]);
			}
			cout<<ans<<endl;
		}
	}
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
