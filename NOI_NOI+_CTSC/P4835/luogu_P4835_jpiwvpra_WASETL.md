一眼二分答案。

记第 $i$ 个人选第 $k$ 个老师为 $(i, k)$。设当前二分的答案为 $d$，第 $i$ 个人原来的老师是 $p_i$。枚举每个人 $i$ 和不能和在一个班的人 $j$，并 $i$ 可能选的老师 $k$。若 $k = p_j$，说明 $i$ 在选 $k$ 的情况下不可能与 $j$ 发生冲突。否则，找到 $k_1 \in \{0, 1, 2\}\land  k_1 \neq p_j \land k_1 \neq k$。则 $(i, k) \Rightarrow(j, k_1)$。同理，找到 $k_2 \in \{0, 1, 2\} \land k_2 \neq p_i \land k_2 \neq k$，则 $(j, k) \Rightarrow (i, k_2)$。发现这和 2-SAT 中条件的转换极其类似，建图求出强连通分量判断是否存在矛盾即可。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1007;
int a[N][N], n, p[N], dfn[N * 3], low[N * 3], st[N * 3], tp, cnt, cnt1, col[N * 3];
bool ins[N * 3];
vector<int> g[N * 3];
void tarjan(int u) {
	dfn[u] = low[u] = ++ cnt;
	st[++ tp] = u, ins[u] = 1;
	for(auto v : g[u]) {
		if(!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
		else if(ins[v]) low[u] = min(low[u], dfn[v]); 
	}
	if(dfn[u] == low[u]) {
		cnt1 ++; int v;
		do {
			v = st[tp --]; ins[v] = 0;
			col[v] = cnt1;
		} while(u != v);
	}
}
int get(int pos, int x) {
	for(int i = 0; i < 3; i ++) 
		if(i != p[pos] && i != x) return pos + n * i;
}
bool check(int d) {
	for(int i = 1; i <= 3 * n; i ++) g[i].clear();
	memset(dfn, 0, sizeof(dfn));
	cnt = 0, cnt1 = 0;
	for(int i = 1; i <= n; i ++) 	
		for(int j = d + 1; j < n; j ++) 
			for(int k = 0; k < 3; k ++) {
				if(k == p[i] || k == p[a[i][j]]) continue;
				int u = i + k * n, v = get(a[i][j], k);
				g[u].push_back(v);
				u = a[i][j] + k * n, v = get(i, k);
				g[u].push_back(v);
			}
	for(int i = 1; i <= 3 * n; i ++) if(!dfn[i]) tarjan(i);
	for(int i = 1; i <= n; i ++) 
		if(col[i] == col[i + n] || col[i] == col[i + 2 * n] || col[i + n] == col[i + 2 * n])
			return false;
	return true;
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i ++) {
		cin >> p[i];
		for(int j = 1; j < n; j ++) cin >> a[i][j]; 
	}
	int l = 0, r = n - 1;
	while(l < r) {
		int mid = l + r >> 1;
		if(check(mid)) r = mid;
		else l = mid + 1;
	}
	cout << l;
	return 0;
}
```
::::
