怎么有这么典的题。

首先考虑把深度关系建成一张 DAG（因为保证有解）。

那显然答案就是一个拓扑序。

然后发现如果边全建出来数量会爆炸。考虑优化它。

显然地，对于一个区间 $x$，假设它覆盖了位置 $p$。

那么：

+ 如果 $p$ 被探测掉了，且区间 $x$ 被探测到。那么探测出来在 $x$ 上面的肯定就在 $x$ 上面，其他（包括覆盖该位置但没被探测到的区间）就在 $x$ 下面。
+ 如果 $p$ 没被探测掉，显然 $p$ 对解决问题是没有意义的。
+ 如果 $p$ 被探测掉了，且区间 $x$ 没被探测到。那么显然被探测到的都在 $x$ 上面，没被探测到的不清楚。

那么分析 $x$ 什么时候可能被加进拓扑排序的队列。必然是 $x$ 覆盖的所有被探测的位置，对于 $x$ 被探测到的位置，$x$ 上面的都已经出队，且对于 $x$ 没被探测到的位置，被探测到的都已经出队。

那很容易想到 $x$ 所有覆盖了且没被探测到 $x$ 的位置，如果探测到的最下面一个区间都出队了，$x$ 就可以入队。

至此，差不多就可以看出线段树优化建图了。

具体地，线段树结构上子节点向父节点连边。$x$ 被探测到就依次往下连，最下面一个向线段树上该点连边。然后每个区间覆盖的位置在线段树上对应点向表示该区间的点连边。

现在的问题就在于，$x$ 区间被探测到的点不能向 $x$ 连边。我们注意到探测一个点只会把一个区间分成两半，只会多 $O(m)$ 个区间，自然可以暴力维护。

具体维护可以使用珂朵莉树，或者直接打标记。珂朵莉树还是比较优雅的。

这里给出一个直接打标记的写法。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, m, N, mx, ind[1200005], cnt, ans[100005], nid[100005], pos[100005], k[100005], pool[1000005], *vvec[100005], *P;
struct ran{
	int l, r, id;
	bool operator < (ran b) const {
		if (this -> l != b.l)
			return this -> l < b.l;
		else
			return this -> r < b.r;
	}
}a[100005];
vector<int> vec, G[1200005];
vector<int> ban[100005];
queue<int> Q;
void build(int u, int l, int r){
	if (l == r){
		mx = max(mx, u);
		return;
	}
	int mid = (l + r) >> 1;
	G[u << 1].emplace_back(u);
	ind[u]++;
	G[u << 1 | 1].emplace_back(u);
	ind[u]++;
	build(u << 1, l, mid);
	build(u << 1 | 1, mid + 1, r);
}
void add(int u, int l, int r, int L, int R, int v){
	if (l > R || r < L)
		return;
	if (L <= l && r <= R){
		G[v].emplace_back(u);
		ind[u]++;
		return;
	}
	int mid = (l + r) >> 1;
	add(u << 1, l, mid, L, R, v);
	add(u << 1 | 1, mid + 1, r, L, R, v);
}
void add2(int u, int l, int r, int L, int R, int v){
	if (l > R || r < L)
		return;
	if (L <= l && r <= R){
		G[u].emplace_back(v);
		ind[v]++;
		return;
	}
	int mid = (l + r) >> 1;
	add2(u << 1, l, mid, L, R, v);
	add2(u << 1 | 1, mid + 1, r, L, R, v);
}
void topo(){
	for (int i = 1; i <= mx + n; i++){
		if (!ind[i])
			Q.push(i);
	}
	while (!Q.empty()){
		int u = Q.front();
		Q.pop();
		if (u > mx)
			ans[++cnt] = a[u - mx].id;
		for (auto v : G[u]){
			ind[v]--;
			if (!ind[v])
				Q.push(v);
		}
	}
}
bool check(){
	for (int i = 1; i <= n; i++)
		if (!ans[i])
			return 0;
	return 1;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	P = pool;
	cin >> n;
	for (int i = 1; i <= n; i++){
		cin >> a[i].l >> a[i].r;
		a[i].id = i;
		vec.emplace_back(a[i].l);
		vec.emplace_back(a[i].r);
	}
	sort(a + 1, a + 1 + n);
	for (int i = 1; i <= n; i++)
		nid[a[i].id] = i;
	cin >> m;
	for (int i = 1; i <= m; i++){
		cin >> pos[i] >> k[i];
		vec.emplace_back(pos[i]);
		vvec[i] = P;
		for (int j = 1; j <= k[i]; j++){
			int x;
			cin >> x;
			*P = nid[x];
			++P; 
		//	vvec[i].emplace_back(nid[x]);
		}
	}
	sort(vec.begin(), vec.end());
	vec.resize(unique(vec.begin(), vec.end()) - vec.begin());
	N = vec.size();
	for (int i = 1; i <= n; i++){
		a[i].l = lower_bound(vec.begin(), vec.end(), a[i].l) - vec.begin() + 1;
		a[i].r = lower_bound(vec.begin(), vec.end(), a[i].r) - vec.begin() + 1;
	}
	build(1, 1, N);
	for (int i = 1; i <= m; i++){
		if (!k[i])
			continue;
		pos[i] = lower_bound(vec.begin(), vec.end(), pos[i]) - vec.begin() + 1;
		for (int j = 1; j <= k[i]; j++)
			ban[vvec[i][j - 1]].emplace_back(pos[i]);
		for (int j = 0; j < k[i] - 1; j++){
			G[mx + vvec[i][j]].emplace_back(mx + vvec[i][j + 1]);
			ind[mx + vvec[i][j + 1]]++;
		}
		add(1, 1, N, pos[i], pos[i], mx + vvec[i][k[i] - 1]);
	}
	for (int i = 1; i <= n; i++){
		int ls = a[i].l - 1;
		for (auto awa : ban[i]){
			if (ls != awa - 1)
				add2(1, 1, N, ls + 1, awa - 1, mx + i);
			ls = awa;
		}
		int p = (ban[i].empty() ? ls : ban[i][ban[i].size() - 1]);
		if (p != a[i].r)
			add2(1, 1, N, p + 1, a[i].r, mx + i);
	}
	topo();
	for (int i = 1; i <= n; i++)
		cout << ans[i] << " ";
	return 0;
}
```
