这就是 NOIP 模拟赛 T1 是吧。

考虑求 $\operatorname{lca}_{i\oplus j}(i,j)=x(x \ne 0)$ 的对数，把点 $x$ 取出来分成若干个连通块，考虑两两连通块之间的贡献，记当前枚举的是点 $u$ 和点 $v$，那么 $\operatorname{lca}_{u\oplus v}(u,v)=x$ 当且仅当 $u \oplus v$ 不属于 $u$ 或 $v$ 的连通块内。也要把包含 $x$ 的点对算上。

考虑 $u \oplus v$ 不满足这个条件的时候会发生什么，不妨设 $u \oplus v$ 和 $u$ 属于同一个连通块，此时考虑点对 $(u \oplus v,v)$ 也是不满足的，也就是说存在一对不满足的，那么一定有另一对也是不满足的，并且不影响其他的点对。

由异或性质知不满足的点对不会对贡献产生影响，统计子树大小即可。对 $n=0$ 特判。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
#define endl '\n'

const int N = 3e6 + 10;

int n,m;
int c[N],sz[N];
vector <int> g[N];

void dfs (int u,int f){
	sz[u] = 1;
	LL now = n - 1,b = 0;
	for (auto v : g[u]){
		if (v == f) continue;
		dfs(v,u);
		sz[u] += sz[v];
		now += b * sz[v];
		b += sz[v];
	}
	now += b * (n - sz[u] - 1);
	if (now & 1) c[u] = 1;
}
void solve(){
	cin >> m; n = (1 << m);
	for (int i = 0 ; i <= n + 1 ; i++) c[i] = sz[i] = 0,g[i].clear();
	for (int i = 1 ; i < n ; i++){
		int u,v;
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}	
	if (!m) return cout << "0\n",void();
	dfs(0,-1);
	int ans = 0;
	for (int i = 0 ; i < n ; i++)
		if (c[i]) ans ^= i;
	cout << ans << endl;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	int T = 1; cin >> T;
	while (T--) solve();
	return 0;
}
```
