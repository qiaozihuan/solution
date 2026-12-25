### 思路
考虑对于 $1 \to i$ 的路径由哪些部分组成。首先发现 $1 \to i$ 的最短路一定需要，然后由于我们需要保证幸福感不为负，所以中途还可能需要从某个节点到这个节点子树内最近的茶馆喝茶后再回来。也就是说，实际上我们就是选择这个最短路上的一些节点走到它子树内回复幸福感。

注意到对于无需走到子树内回复的节点是没有额外贡献的，因此我们考虑对于所有的需要到子树内回复的节点进行 dp。先预处理出每个节点距离子树内最近的茶馆的距离 $w_i$，没有为 inf，再处理出每个节点的深度 $dep_i$。设 $dp_i$ 表示从 $1$ 走到 $i$ 并且在 $i$ 号节点内回复后回到 $i$ 的最小硬币消耗。由于我们在 $1\to i$ 的路径上不会回头，因此我们考虑从当前这个节点的某个祖先 $j$ 转移过来。考虑 $j$ 转移到 $i$ 有什么限制。发现我们的幸福感需要支持我们从 $j$ 子树内最近的茶馆走到 $j$，然后从 $j$ 走到 $i$ 并前往 $i$ 子树内最近的茶馆。因此需要满足 $w_j + dep_i - dep_j + w_i \le k$。转移方程为 $dp_i = \min(dp_j + dep_i - dep_j + 2\times w_i)$。

注意到 $dp$ 有可能成为不了答案，因为实际上如果我们需要求 $i$ 号节点的答案是不需要到子树内回复的。因此我们考虑额外转移一个 $ans_i$ 表示 $i$ 的答案。转移的限制类似，需要满足 $w_j + dep_i - dep_j \le k$，转移方程为 $ans_i = \min(dp_j + dep_i - dep_j)$。

发现上面的条件是个偏序问题，考虑将 $i,j$ 放到异侧，变成 $dep_i + w_i \le k + dep_j - w_j$ 和 $dep_i \le k + dep_j - w_j$。注意到右侧的条件相同，因此可以将 $dp_j - dep_j$ 存到以 $k + dep_j - w_j$ 的下标上，每次转移时就是找到满足条件的下标上的权值最小值。由于同时还需要满足祖先的限制，我们需要一个能同时处理偏序和祖先限制的数据结构，这使得我们想到树上主席树。我们只需要从根节点往下 dp 的同时用主席树优化转移即可。复杂度 $O(n\log n)$。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3e5 + 5;

int n, k, w[N], dp[N], ans[N], dep[N], book[N], tot, val[N], idx, rot[N];

map <int, int> mp;

struct Node {
	int to, w;
};

vector <Node> a[N];

bool vis[N];

void dfs(int p, int f) {
	if(vis[p])
		w[p] = 0;
	
	for(auto it : a[p]) {
		if(it.to == f)
			continue;
		
		dep[it.to] = dep[p] + it.w;
		dfs(it.to, p);
		w[p] = min(w[p], w[it.to] + it.w);
	}
}

struct node {
	int ls, rs, mn;
} tr[N * 25];

#define mid (l + r >> 1)
#define ls(p) (tr[p].ls)
#define rs(p) (tr[p].rs)

void Push_Date(int p, int las, int l, int r, int x, int v) {
	tr[p] = tr[las];
	tr[p].mn = min(tr[p].mn, v);
	
	if(l == r)
		return;
	
	if(x > mid) {
		rs(p) = ++ idx;
		tr[rs(p)].mn = 3e14;
		Push_Date(rs(p), rs(las), mid + 1, r, x, v);
	}
	else {
		ls(p) = ++ idx;
		tr[ls(p)].mn = 3e14;
		Push_Date(ls(p), ls(las), l, mid, x, v);
	}
}

int Query(int p, int l, int r, int v) {
	if(!p)
		return 3e14;
	
	if(book[l] >= v)
		return tr[p].mn;
	
	if(l == r)
		return 3e14;
	
	if(v > book[mid])
		return Query(rs(p), mid + 1, r, v);
	else
		return min(Query(ls(p), l, mid, v), Query(rs(p), mid + 1, r, v));	
}

void DP(int p, int f) {
	if(p == 1)
		rot[p] = ++ idx,
		tr[rot[p]].mn = 3e14,
		Push_Date(rot[p], 0, 1, tot, mp[k - w[p] + dep[p]], 0);
	else {
		dp[p] = Query(rot[f], 1, tot, dep[p] + w[p]);
		ans[p] = Query(rot[f], 1, tot, dep[p]);
		dp[p] += dep[p] + 2 * w[p];
		ans[p] += dep[p];
		rot[p] = ++ idx;
		tr[rot[p]].mn = 3e14;
 		Push_Date(rot[p], rot[f], 1, tot, mp[k - w[p] + dep[p]], dp[p] - dep[p]);
	}
	
	for(auto it : a[p]) {
		if(it.to == f)
			continue;
			
		DP(it.to, p);
	}
}

signed main() {
//	freopen("travel.in", "r", stdin);
//	freopen("travel.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	tr[0].mn = 3e14;
	cin >> n >> k;
	
	for(int i = 1; i < n; i ++) {
		int u, v, w;
		cin >> u >> v >> w;
		a[u].push_back({v, w});
		a[v].push_back({u, w});
	}
	
	for(int i = 1; i <= n; i ++) {
		w[i] = 3e14;
		cin >> vis[i];
	}
	
	dfs(1, 0);
	w[1] = 0;
	
	for(int i = 1; i <= n; i ++)
		val[i] = k - w[i] + dep[i];
	
	sort(val + 1, val + n + 1);
	
	for(int i = 1; i <= n; i ++)
		if(i == 1 || val[i] != val[i - 1])
			mp[val[i]] = ++ tot,
			book[tot] = val[i];
	
	DP(1, 0);
	
	for(int i = 2; i <= n; i ++)
		cout << (ans[i] >= 3e14 ? -1 : ans[i]) << ' ';
		
	return 0;
}
```
