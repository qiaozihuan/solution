### $T=0$

每条边只往返一次就能使经过的边数最少，为 $2n-2$。

设 $f_u$ 为 $u$ 子树内的最小代价，$sum_u$ 为 $u$ 子树中所有节点的 $a$ 之和，$siz_u$ 为 $u$ 子树的大小。遍历顺序 $(v_1,v_2,\dots,v_k)$ 的代价为

$$\sum\limits_{i=1}^k\left( sum_{v_i} \cdot \left( \sum_{j=1}^{i-1} siz_{v_j} \cdot 2+1 \right)+f_{v_i} \right)$$

考虑 Exchange Argument。若交换 $v_i,v_{i+1}$ 更优，则必须有

$$S \cdot sum_i+(S+siz_{i}) \cdot sum_{i+1}>S \cdot sum_{i+1}+(S+siz_{i+1}) \cdot sum_i$$

即 $siz_i \cdot sum_{i+1}>siz_{i+1} \cdot sum_i$。以此为比较条件对 $u$ 的子节点进行排序即可得到最优的遍历顺序，然后用上面的式子算一下就能得到 $f_u$。复杂度 $O(n \log n)$。

### $T=1$

最终一定停在某个深度最深的节点上，那么最少边数就是 $2n-2-\text{maxdep}$。

这时候需要把某棵包含最深节点的子树扔到最后遍历。先照样把 $f_u$ 算出来，然后枚举所有包含最深节点的子树，把它原来的代价扣掉，再把新的代价加上即可。需要预处理一些前后缀和，可做到 $O(n \log n)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 2e5 + 10;
const int INF = 4e18;
vector <int> adj[MAXN];
bool tag[MAXN];
int siz[MAXN], dep[MAXN], p[MAXN], a[MAXN], sum[MAXN], f[MAXN], g[MAXN], ans[MAXN], pre[MAXN], suf[MAXN], n, t, maxn;
bool cmp(int u, int v){
	return siz[u] * sum[v] < siz[v] * sum[u];
}
void dfs1(int u, int fa){
	siz[u] = 1;
	sum[u] = a[u];
	for (int v : adj[u]){
		if (v == fa){
			continue;
		}
		dep[v] = dep[u] + 1;
		maxn = max(maxn, dep[v]);
		dfs1(v, u);
		siz[u] += siz[v];
		sum[u] += sum[v];
	}
	return;
}
void dfs2(int u, int fa){
	vector <int> son;
	for (int v : adj[u]){
		if (v == fa){
			continue;
		}
		dfs2(v, u);
		tag[u] |= tag[v];
		son.push_back(v);
	}
	sort(son.begin(), son.end(), cmp);
	int k = son.size();
	for (int i = 0; i < k; i++){
		int v = son[i];
		f[u] += sum[v] * ((i ? pre[i - 1] : 0) + 1) + f[v];
		pre[i] = (i ? pre[i - 1] : 0) + 2 * siz[v];
	}
	suf[k] = 0;
	for (int i = k - 1; i >= 0; i--){
		suf[i] = suf[i + 1] + sum[son[i]];
	}
	g[u] = (k == 0 ? 0 : INF);
	for (int i = 0; i < k; i++){
		int v = son[i];
		if (tag[v]){
			g[u] = min(g[u], f[u] - sum[v] * (i ? pre[i - 1] : 0) - f[v] - siz[v] * 2 * suf[i + 1] + sum[v] * (pre[k - 1] - siz[v] * 2) + g[v]);
		}
	}
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> t;
	for (int i = 2; i <= n; i++){
		cin >> p[i] >> a[i];
		adj[i].push_back(p[i]);
		adj[p[i]].push_back(i);
	}
	dfs1(1, 0);
	for (int i = 1; i <= n; i++){
		if (dep[i] == maxn){
			tag[i] = true;
		}
	}
	dfs2(1, 0);
	if (t == 0){
		cout << 2 * (n - 1) << " ";
		cout << f[1] << "\n";
	}
	else{
		cout << 2 * (n - 1) - maxn << " ";
		cout << g[1] << "\n";
	}
	return 0;
}
```

:::
