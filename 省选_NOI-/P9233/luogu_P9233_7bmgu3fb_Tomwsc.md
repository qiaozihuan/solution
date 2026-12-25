# P9233 [蓝桥杯 2023 省 A] 颜色平衡树 题解

## 思路

算法标签里说要用树上启发式合并，所以考虑用 dsu on tree。

我们可以使用一个桶来记录每个颜色出现的次数，然后实时维护所有颜色出现次数的最大值 $maxn$。那怎样判断每个颜色的出现次数是否相等呢？设有 $cnt$ 个颜色的出现次数为 $maxn$，$sx_u$ 表示子树 $u$ 的大小，则显然有当 $cnt\times maxn = sz_u$ 时有子树 $u$ 为颜色平衡树。

每次删除轻儿子状态时只需要把其对应的颜色在桶中删减然后令 $maxn\leftarrow 0$，$cnt\leftarrow 0$ 即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define inf (1ll << 62)
#define pb push_back
#define mp make_pair
#define PII pair<int , int>
#define fi first
#define se second
using namespace std;
const int MAXN = 2e5 + 10;
int n , maxn , cnt;
vector<int>c(MAXN) , sz(MAXN) , son(MAXN) , ans(MAXN) , tot(MAXN) , G[MAXN];

void dfs1(int u , int fa) {
	sz[u] = 1;
	for(auto v : G[u]) {
		if(v == fa) continue;
		dfs1(v , u);
		sz[u] += sz[v];
		if(sz[son[u]] < sz[v]) {
			son[u] = v;
		}
	}
	return;
}

void add(int u , int fa , int p) {
	tot[c[u]] ++;
	if(tot[c[u]] > maxn) {
		maxn = tot[c[u]];
		cnt = 1;
	} else if(maxn == tot[c[u]]) {
		cnt ++;
	}
	for(auto v : G[u]) {
		if(v == fa || v == p) continue;
		add(v , u , p);
	}
	return;
}

void del(int u , int fa) {
	tot[c[u]] --;
	for(auto v : G[u]) {
		if(v == fa) continue;
		del(v , u);
	}
	return;
}

void dfs2(int u , int fa) {
	for(auto v : G[u]) {
		if(v == fa || v == son[u]) continue;
		dfs2(v , u);
		del(v , u);
		maxn = cnt = 0;
	}
	if(son[u]) dfs2(son[u] , u);
	add(u , fa , son[u]);
	ans[u] = ((cnt * maxn) == sz[u]);
	return;
}

inline void solve() {
	cin >> n;
	for(int i = 1;i <= n;i ++) {
		int fa;
		cin >> c[i] >> fa;
		if(i == 1) continue;
		G[fa].pb(i);
		G[i].pb(fa);
	}
	dfs1(1 , 0);
	dfs2(1 , 0);
	int cnt = 0;
	for(int i = 1;i <= n;i ++) {
		cnt += ans[i];
	}
	cout << cnt << "\n";
	return;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int t = 1;
	while(t --) {
		solve();
	}
	return 0;
}
```
