好题啊！

发现这个删除是有个单调性在的，所以考虑记 $dp_u$ 表示 $u$ 深度最小的祖先，满足删去这个祖先到 $u$ 这条链上的边后，$1$ 能够到达 $u$。这样从更深的祖先开始删也一定是能走到 $u$ 的。为了方便，这个 dp 值存这个祖先对应的深度。

对于 dp 的转移，初始时令所有 $dp_u=dep_u$，然后对于每条非树边 $u\to v$，相当于做转移 $\min_{x\in path(u,lca(u,v))}dp_x\to dp_v$。发现这个 dp 的顺序有点讲究，事实上直接按照拓扑序的顺序做就是对的，路径上 dp 值的 $\min$ 可以直接倍增维护。

现在考虑一组询问 $(a,b)$。对于任意一个 $b$ 子树内的点 $c$，如果 $c$ 到 $b$ 的路径上存在一个点是 $1$ 能够到达的，那么我们从 $1$ 走到这个点再沿着树边继续向下就能到当前点。如果 $c$ 到 $b$ 的路径上不存在其他点是 $1$ 能够到达的，那么我们只需要检查是否有 $dp_c\le dep_a$ 即可检查 $c$ 能不能到达，因为反正 $c$ 到 $b$ 上的其他点没有用，删掉没有影响。经过以上分析，$c$ 能够到达当且仅当 $\min_{x\in path(b,c)}dp_x\le dep_a$。

把询问挂在 $b$ 上，相当于问子树内几个点到当前点路径上 $dp$ 值的 $\min$ 不超过 $dep_a$。考虑离线后使用线段树合并维护，具体来说把 dp 值插入到权值线段树上，把 $u$ 的儿子 $v$ 的线段树合并过来后，将权值大于 $dp_u$ 的部分的和先加到 $dp_u$ 的位置上，然后再把这些点从线段树上删去，这样就实现了和父亲 dp 值取 $\min$ 的效果，询问时直接查询一段前缀和即可。

时间复杂度 $O((n+q)\log n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define deb(x) cerr << #x"=" << x << '\n'
using namespace std;
const int N = 2e5 + 5, INF = 1e18;
int n, m, q, ans[N];
int tot, in[N], ord[N], dp[N];
int sz[N], dep[N], fa[N], anc[N][20], mn[N][20];
bool vis[N];
vector<int> e[N], T[N], G[N];
vector<pair<int, int>> qry[N];
void dfs1(int now, int pa){
	vis[now] = sz[now] = 1;
	fa[now] = anc[now][0] = pa;
	dep[now] = dep[pa] + 1;
	For(i, 1, 19) anc[now][i] = anc[anc[now][i - 1]][i - 1];
	for(int to : e[now]){
		if(vis[to]){
			G[now].push_back(to);
			continue;
		}
		T[now].push_back(to);
		dfs1(to, now);
		sz[now] += sz[to];
	}
}
int LCA(int x, int y){
	if(dep[x] < dep[y]) swap(x, y);
	Rof(i, 19, 0) if((dep[x] - dep[y]) >> i & 1) x = anc[x][i];
	if(x == y) return x;
	Rof(i, 19, 0) if(anc[x][i] != anc[y][i]) x = anc[x][i], y = anc[y][i];
	return fa[x];
}
int jump(int x, int y){
	if(dep[x] < dep[y]) swap(x, y);
	int res = INF;
	Rof(i, 19, 0) if((dep[x] - dep[y]) >> i & 1) res = min(res, mn[x][i]), x = anc[x][i];
	res = min(res, mn[x][0]);
	return res;
}
int rt[N], sum[N << 5], ls[N << 5], rs[N << 5];
void modify(int p, int v, int l, int r, int &now){
	if(!now) now = ++tot;
	sum[now] += v;
	if(l == r) return;
	int mid = (l + r) >> 1;
	if(p <= mid) modify(p, v, l, mid, ls[now]);
	else modify(p, v, mid + 1, r, rs[now]);
}
void erase(int x, int y, int l, int r, int &now){
	if(x <= l && r <= y) return now = 0, void();
	int mid = (l + r) >> 1;
	if(x <= mid) erase(x, y, l, mid, ls[now]);
	if(y > mid) erase(x, y, mid + 1, r, rs[now]);
	sum[now] = sum[ls[now]] + sum[rs[now]];
}
int query(int x, int y, int l, int r, int now){
	if(!now) return 0;
	if(x <= l && r <= y) return sum[now];
	int mid = (l + r) >> 1, ans = 0;
	if(x <= mid) ans += query(x, y, l, mid, ls[now]);
	if(y > mid) ans += query(x, y, mid + 1, r, rs[now]);
	return ans;
}
int merge(int x, int y){
	if(!x || !y) return x | y;
	sum[x] += sum[y];
	ls[x] = merge(ls[x], ls[y]);
	rs[x] = merge(rs[x], rs[y]);
	return x;
}
void dfs2(int now){
	modify(dp[now], 1, 1, n, rt[now]);
	for(int to : T[now]){
		dfs2(to);
		rt[now] = merge(rt[now], rt[to]);
	}
	int val = dp[now] == n ? 0 : query(dp[now] + 1, n, 1, n, rt[now]);
	modify(dp[now], val, 1, n, rt[now]);
	if(dp[now] != n) erase(dp[now] + 1, n, 1, n, rt[now]);
	for(auto [frm, id] : qry[now]) ans[id] = sz[now] - query(1, dep[frm], 1, n, rt[now]);
}
void Solve(){
	cin >> n >> m >> q;
	For(i, 1, m){
		int x, y; cin >> x >> y;
		e[x].push_back(y); in[y]++;
	}
	For(i, 1, n) sort(e[i].begin(), e[i].end());
	queue<int> Q;
	For(i, 1, n) if(!in[i]) Q.push(i);
	while(!Q.empty()){
		int now = Q.front(); Q.pop();
		ord[++tot] = now;
		for(int to : e[now]){
			in[to]--;
			if(!in[to]) Q.push(to);
		}
	}
	tot = 0; dfs1(1, 0);
	For(i, 1, n) dp[i] = dep[i];
	For(i, 1, n){
		int now = ord[i];
		mn[now][0] = dp[now];
		For(j, 1, 19) mn[now][j] = min(mn[now][j - 1], mn[anc[now][j - 1]][j - 1]);
		for(int to : G[now]){
			int lca = LCA(now, to);
			dp[to] = min(dp[to], jump(now, lca));
		}
	}
	For(i, 1, q){
		int a, b; cin >> a >> b;
		qry[b].push_back({a, i});
	}
	dfs2(1);
	For(i, 1, q) cout << ans[i] << '\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
