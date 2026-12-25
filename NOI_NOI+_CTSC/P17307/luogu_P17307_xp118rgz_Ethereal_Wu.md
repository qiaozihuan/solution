## 题意

给定一棵 $n$ 个节点的树，每个节点为白色 $s_u=1$ 或黑色 $s_u=0$。从根节点 $1$ 出发，求走到每个节点最少需要经过多少个黑色节点。行走时单次移动不能超过 $k$ 条边，多组数据。保证 $\sum n\le 5\times 10^5$。

## 思路

考虑转化题意。在初始位置 $1$ 时，我们拥有 $k$ 点体力，此时答案为 $ans=0$。每走一步需要消耗一点体力。每到达一个点，将这一点的答案设为 $ans+[s_u=0]$。如果到达一个白点，将体力重置为 $k$；否则如果体力耗尽，将体力重置为 $k$ 并将答案 $+1$。

考虑模拟这一游走过程。贪心地想，我们肯定是尽量沿最短路径走向目标点。只有一个例外，那就是体力快要耗尽时，去一个最近的白点补充体力。设当前处在点 $u$，体力值为 $f$，到最近的白点距离为 $dis_u$。则我们有公式：

$$
f=\max(f, k-dis_u)
$$

转移条件是 $f\ge dis_u$。

这样，我们只需要换根 dp 预处理出所有 $dis_u$，然后 dfs 模拟即可。

进一步我们发现，$dis_u$ 可以改为 $u$ 的子树内到 $u$ 最近的白点距离。原因是，假如这个白点在 $u$ 的子树外，那么在祖先 $anc$ 处，一定有 $f'\ge k-dis_{anc}$，于是在 $u$ 处也一定有 $f\ge k-dis_u$，不需要更新。这样可以省去换根。

时空复杂度 $\mathcal{O}(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define fastio ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define MIKU 0
using namespace std;

struct Edge { int v, nxt; } tr[1000005];
int h[500005], tot;
void addE(int u, int v) { tr[tot] = {v, h[u]}; h[u] = tot ++; }

const int inf = 0x3f3f3f3f;
int T, n, k;
int ans[500005], dis[500005];
string s;

void init() {
	tot = 0;
	for(int i=1; i<=n; i++) {
		dis[i] = inf; 
		h[i] = -1;
		ans[i] = 0;
	}
}

void dfs(int u, int fa) {
	if(s[u] == '1') dis[u] = 0;
	for(int e=h[u]; ~e; e=tr[e].nxt) {
		int v = tr[e].v;
		if(v == fa) continue;
		dfs(v, u);
		dis[u] = min(dis[u], dis[v]+1);
	}
}

void tour(int u, int fa, int f, int res) {
	ans[u] = res + (s[u]=='0');
	if(s[u] == '1') f = k;
	if(!f) res ++, f = k;
	if(f >= dis[u]) f = max(f, k-dis[u]);
	for(int e=h[u]; ~e; e=tr[e].nxt) {
		int v = tr[e].v;
		if(v == fa) continue;
		tour(v, u, f-1, res);
	}
}

void work() {
	cin>>n>>k>>s;
	s = "#" + s;
	init();
	for(int i=1; i<n; i++) {
		int u, v; cin>>u>>v;
		addE(u, v); addE(v, u);
	}
	dfs(1, 0);
	tour(1, 0, k, 0);
	for(int i=2; i<=n; i++) cout<<ans[i]<<' ';
	cout<<'\n';
}

signed main() {
	fastio;
	cin>>T;
	while(T--) work();
	return MIKU;
}
```
