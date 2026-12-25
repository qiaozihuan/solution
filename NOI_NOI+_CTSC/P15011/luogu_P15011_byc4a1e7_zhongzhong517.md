纪念场切的第一道紫题。
## 题意
在一个 $n$ 个点，$m$ 条带权边的有向简单图上，每个点有 $p_i$ 个物体。有 $s$ 个目标，第 $i$ 个目标在第 $t_i$ 个点，容量为 $c_i$。求出最小的时间使得每个物体都能够在规定时间内到达一个目标，且所有目标上的物体数量不超过其容量，或判断不存在。
## 思路
一看这个 $s\le 18$，就能想到直接在反图上给所有点跑一边单源最短路，然后得到每个点到这些点的距离。发现没有贪心策略，所以考虑二分答案。然后就能得到每个节点能前往哪些节点。

这时，又能得到每个节点能去的节点。将这些节点进行状态压缩，得到每个状态至少需要的容量 $w_i$（只是刚好当前状态，后面还要加入子集），实际的容量是里面每个元素的容量之和。如果至少需要的容量大于实际容量，则不可行。

还有一个小小的剪枝，也就是如果当前状态的 $w_i=0$，就不需要考虑。因为如果不满足，则其子集一定有一个不满足了。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
struct node{
	int id, w;
	bool operator < (node a) const {
		return w > a.w;
	}
};
int n, m, s, tot, p[100005], t[100005], c[100005], w[1 << 20], sw[1 << 20], dis[20][100005], a[2000005];
vector<node> g[100005], r[100005];
bool vis[100005];
void dijk(int x){
	memset(dis[x], 0x3f, sizeof dis[x]);
	memset(vis, 0, sizeof vis);
	priority_queue<node> q;
	q.push({t[x], 0});
	dis[x][t[x]] = 0;
	while(!q.empty()){
		node T = q.top();
		q.pop();
		if(vis[T.id]) continue;
		vis[T.id] = 1;
		for(auto i : r[T.id]){
			if(dis[x][T.id] + i.w >= dis[x][i.id]) continue;
			dis[x][i.id] = dis[x][T.id] + i.w;
			q.push({i.id, dis[x][i.id]});
		}
	}
}
void dfs(int step, int m, int mask){
	if(step >= s){
		sw[m] += w[mask];
		return;
	}
	if(((m >> step) & 1) == 1) dfs(step + 1, m, mask + (1 << step));
	dfs(step + 1, m, mask);
}
bool check(int x){
	x = a[x];
	memset(w, 0, sizeof w);
	memset(sw, 0, sizeof sw);
	for(int i = 1; i <= n; i++){
		int mask = 0;
		for(int j = 1; j <= s; j++){
			if(dis[j][i] <= x) mask += (1 << j - 1);
		}
		w[mask] += p[i];
	}
	for(int i = 0; i < (1 << s); i++){
		if(!w[i]) continue;
		dfs(0, i, 0);
		int sum = 0;
		for(int j = 0; j < s; j++){
			if((i >> j) & 1) sum += c[j + 1];
		}
		if(sw[i] > sum) return 0;
 	}
	return 1;
}
signed main(){
//	freopen("escape.in", "r", stdin);
//	freopen("escape.out", "w", stdout);
	cin.tie(0) -> sync_with_stdio(0);
	cin >> n >> m >> s;
	for(int i = 1; i <= n; i++) cin >> p[i];
	for(int i = 1; i <= m; i++){
		int u, v, w;
		cin >> u >> v >> w;
		g[u].push_back({v, w});
		r[v].push_back({u, w});
	}
	for(int i = 1; i <= s; i++) cin >> t[i] >> c[i];
	for(int i = 1; i <= s; i++) dijk(i);
	int maxn = 0;
	for(int i = 1; i <= s; i++){
		for(int j = 1; j <= n; j++){
			if(dis[i][j] <= 1e15) a[++tot] = dis[i][j];
		}
	}
	sort(a + 1, a + tot + 1);
	tot = unique(a + 1, a + tot + 1) - (a + 1);
	int l = 0, r = tot + 1;
	while(l < r){
		int mid = (l + r) / 2;
		if(check(mid)) r = mid;
		else l = mid + 1;
	}
	if(l == tot + 1) cout << -1;
	else cout << a[l];
	return 0;
}
```
