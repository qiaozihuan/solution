非常神秘的做法，可能写的不是很好（  
你发现若不用水晶，那么每条边都至少走两遍，答案是 $\sum 2w_i$。若从 $u$ 传送到 $v$，你发现 $v$ 是 $u$ 的祖先时最优，这样 $u$ 到 $v$ 的路径上的边只会走一次，答案减去路径上的边权和。  

于是问题转换成了，树上有最多 $j$  条竖直路径，且路径两两不交，问所有路径上边权和的最大值。  

显然一条路径一定有一个端点是叶子。把路径上的点称为黑点，其它的是白点。考虑贪心，每次选一个叶子往上跳，直到跳到黑点，然后把路径上的点全变成黑点，把边权加进答案里。  
![](https://cdn.luogu.com.cn/upload/image_hosting/zfpr60np.png)  
当然这是假的。在上图中，$j=1$ 时选 $(1,2)$ 最优，而 $j=2$ 时选 $(4,2),(1,3)$ 最优。多考虑一下跳到顶的时候要不要把连边换过来就行。  

:::info[贪心的证明]
源点连向每个叶子，容量为 $1$，费用为 $0$。  
对于每条边，下面的点连向上面的点，容量为 $1$，费用为边权。  
把每个点拆成入点和出点。  
每个点都连向汇点，容量为 $\infty$，费用为 $0$。  
你发现求的就是流量最多为 $j$ 时的最大费用，每次贪心就是找一条增广路。
:::

:::info[$O(nk)$ 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5;
typedef pair<int, int> pii;
#define ll long long
namespace Pinball{
	int n, m, fa[N];
	vector<pii> G[N];
	vector<int> lf;
	ll dis[N], tw[N], val[N], val2[N];
	int dfn[N], dfr[N], rnk[N], tot, lc[N];
	bool il[N];
	void dfs(int u, int f){
		if (G[u].size() == 1 && f) lf.emplace_back(u), il[u] = 1;
		fa[u] = f;
		int p = -1;
		dfn[u] = ++tot;
		rnk[tot] = u;
		for (auto [v, w] : G[u]){
			if (v == f) continue;
			tw[v] = w;
			dis[v] = dis[u] + w;
			dfs(v, u);
		}
		dfr[u] = tot;
	}
	bool vis[N];
	ll ans[N];
	void Purgatory(){
		cin >> n >> m;
		for (int i = 0;i <= n;i++) ans[i] = 1e18;
		ll sum = 0;
		for (int i = 1;i < n;i++){
			int u, v, w;
			cin >> u >> v >> w;
			G[u].emplace_back(v, w);
			G[v].emplace_back(u, w);
			sum += w * 2;
		}
		dfs(1, 0);
		for (int i : lf) val[i] = dis[i];
		vis[1] = 1;
		for (int o = 0;o < min((int)lf.size(), m);o++){
			ll mx = 0;
			int p = -1;
			for (int u : lf){
				if (vis[u]) continue;
				ll t = max(val[u], val2[u]);
				if (t > mx){
					mx = t;
					p = u;
				}
			}
			if (p == -1) break;
			sum -= mx;
			vis[p] = 1;
			int x;
			int tp = p;
			while (1){
				x = p;
				p = fa[p];
				if (!vis[p]){
					lc[p] = x;
				}
				else{
					if (val[tp] > val2[tp]){
						lc[p] = x;
					}
				}
				for (auto [v, w] : G[p]){
					if (v == fa[p]) continue;
					if (v == lc[p]) continue;
					if (v == x) continue;
					if (vis[v]) continue;
					for (int i = dfn[v];i <= dfr[v];i++){
						int u = rnk[i];
						if (!il[u]) continue;
						val[u] = w - tw[lc[p]] + dis[u] - dis[v];
						val2[u] = dis[u] - dis[v];
					}
				}
				if (vis[p]) break;
				vis[p] = 1;
			}
			ans[o + 1] = sum;
		}
		for (int i = 1;i <= m;i++) ans[i] = min(ans[i], ans[i - 1]);
		for (int i = 1;i <= m;i++) cout << ans[i] << '\n';
	}
}
signed main(){
	cin.tie(0)->sync_with_stdio(false);
	int T = 1;
	while (T--) Pinball::Purgatory();
	return 0;
}
```
:::  
$val$ 表示换边时的答案，$val2$ 表示不换边时的答案，$dis_i$ 表示 $i$ 到根的路径的边权和，$tw_i$ 表示点 $i$ 上面那条边的边权。  

考虑用两棵线段树去维护每个叶子的 $val$ 和 $val2$。把叶子按照 dfs 序排序后每次操作就是一个区间。你发现你要支持，有一个序列 $b_i$，要给 $b_i$ 区间赋值和区间加，查询 $dis_i+b_i$ 的全局最大值和最大值位置，这是简单的。区间加是为了换边。  

你发现你需要枚举儿子中的白点，白点的儿子可以暴力枚举，但是暴力枚举黑点的儿子是 $O(\sum deg_i^2)$ 的，爆！  

考虑对于每个点，把所有儿子按变黑的顺序排序。对于一个点 $u$，设 $ls$ 表示 $u$ 下面的连边的权值，初始为 $0$，$mxd_i$ 为点 $i$ 的子树中 $dis$ 的最大值。现在需要支持每次从儿子中选出 $mxd_v-dis_v+\max(0,tw_v-ls)$ 最大的那个，然后更新 $ls$，将 $v$ 插到儿子序列的末尾后删除它。这个也是简单的，以 $tw$ 为下标开一棵线段树就行。  

维护 $val$ 和 $val2$ 那里可能写得不是很清楚，可以看代码理解一下（  
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5+5;
#define ll long long
typedef pair<int, int> pii;
typedef pair<ll, int> pli;
namespace Pinball{
	int n, m, fa[N];
	vector<pii> G[N];
	vector<int> lf;
	ll dis[N], tw[N], a[N], mxd[N];
	int dfn[N], dfr[N], rnk[N], tot, lc[N];
	bool il[N];
	void dfs2(int u, int f){
		fa[u] = f;
		int p = -1;
		for (int i = 0;i < G[u].size();i++){
			if (G[u][i].first == f) p = i;
		}
		if (p >= 0) G[u].erase(G[u].begin() + p);
		mxd[u] = dis[u];
		for (auto [v, w] : G[u]){
			if (v == f) continue;
			dis[v] = dis[u] + w;
			tw[v] = w;
			dfs2(v, u);
			mxd[u] = max(mxd[u], mxd[v]);
		}
	}
	void dfs(int u, int f){
		fa[u] = f;
		if (G[u].size() == 0){
			lf.emplace_back(u);
			dfn[u] = dfr[u] = ++tot;
			a[tot] = dis[u];
			rnk[tot] = u;
			return;
		}
		int p = -1;
		dfn[u] = 1e9;
		for (auto [v, w] : G[u]){
			if (v == f) continue;
			dfs(v, u);
			dfn[u] = min(dfn[u], dfn[v]);
			dfr[u] = max(dfr[u], dfr[v]);
		}
	}
	bool vis[N];
	ll ans[N];
	#define fir first
	#define sec second
struct sgt{
	int L[N << 2], R[N << 2];
	ll tg[N << 2], tg2[N << 2];
	ll mx[N << 2], mx2[N << 2];
	int mp[N << 2], mp2[N << 2];
	#define lid (id << 1)
	#define rid (id << 1 | 1)
	void pushup2(int id){
		mx2[id] = max(mx2[lid], mx2[rid]);
		if (mx2[lid] >= mx2[rid]) mp2[id] = mp2[lid];
		else mp2[id] = mp2[rid];
	}
	void pushup(int id){
		mx[id] = max(mx[lid], mx[rid]);
		if (mx[lid] >= mx[rid]) mp[id] = mp[lid];
		else mp[id] = mp[rid];
	}
	void ptag(int id, ll t1, ll t2){
		if (t2 == -1e18){
			mx2[id] += t1;
			if (tg2[id] != -1e18) tg2[id] += t1, tg[id] = 0;
			else tg[id] += t1;
		}
		else{
			mx2[id] = mx[id] + t2;
			mp2[id] = mp[id];
			tg2[id] = t2;
			tg[id] = 0;
		}
	}
	void pushdown(int id){
		if (tg2[id] != -1e18 || tg[id]) ptag(lid, tg[id], tg2[id]), ptag(rid, tg[id], tg2[id]);
		tg[id] = 0, tg2[id] = -1e18;
	}
	void build(int id, int l, int r){
		L[id] = l, R[id] = r;
		tg[id] = 0, tg2[id] = -1e18;
		if (l == r){
			mp[id] = mp2[id] = l;
			mx[id] = mx2[id] = a[l];
			return;
		}
		int mid = l + r >> 1;
		build(lid, l, mid);
		build(rid, mid + 1, r);
		pushup(id);
		pushup2(id);
	}
	void add(int id, int l, int r, ll t1, ll t2){
		if (l > r) return;
		if (l <= L[id] && R[id] <= r) return ptag(id, t1, t2);
		pushdown(id);
		int mid = L[id] + R[id] >> 1;
		if (r <= mid) add(lid, l, r, t1, t2);
		else if (l > mid) add(rid, l, r, t1, t2);
		else add(lid, l, mid, t1, t2), add(rid, mid + 1, r, t1, t2);
		pushup2(id);
	}
	void del(int id, int p){
		if (L[id] == R[id]){
			mx[id] = mx2[id] = -1e18;
			return;
		}
		pushdown(id);
		int mid = L[id] + R[id] >> 1;
		if (p <= mid) del(lid, p);
		else del(rid, p);
		pushup(id);
		pushup2(id);
	}
}t1, t2;
namespace t3{
	struct node{
		int ls, rs;
		pli mx1, mx2;
		node() : ls(0), rs(0), mx1({1e18, 0}), mx2({1e18, 0}){}
	}tr[N*31];
	set<pli> s[N];
	int rt, tot1, tot2;
	void clear(){
		while (tot2 > n){
			tr[tot2] = node();
			--tot2;
		}
		tot2 = n;
		while (tot1 > 0){
			tr[tot1] = node();
			s[tot1].clear();
			--tot1;
		}
		rt = 0;
	}
	#define ls(p) tr[p].ls
	#define rs(p) tr[p].rs
	#define mx1(p) tr[p].mx1
	#define mx2(p) tr[p].mx2
	void ins(int &p, int l, int r, int x, pli k){
		if (!p){
			if (l == r) p = ++tot1;
			else p = ++tot2;
		}
		if (l == r){
			s[p].emplace(k);
			pli mx = *s[p].begin();
			mx1(p) = mx;
			mx2(p) = mx1(p);
			mx2(p).fir -= l;
			return;
		}
		int mid = l + r >> 1;
		if (x <= mid) ins(ls(p), l, mid, x, k);
		else ins(rs(p), mid + 1, r, x, k);
		mx1(p) = min(mx1(ls(p)), mx1(rs(p)));
		mx2(p) = min(mx2(ls(p)), mx2(rs(p)));
	}
	pli query(int p, int l, int r, int ql, int qr, int op){
		if (ql > qr) return {1e18, 0};
		if (ql <= l && r <= qr) return (op == 1 ? mx1(p) : mx2(p));
		int mid = l + r >> 1;
		if (qr <= mid) return query(ls(p), l, mid, ql, qr, op);
		else if (ql > mid) return query(rs(p), mid + 1, r, ql, qr, op);
		return min(query(ls(p), l, mid, ql, mid, op), query(rs(p), mid + 1, r, mid + 1, qr, op));
	}
	void del(int p, int l, int r, int x, pli k){
		if (l == r){
			s[p].erase(k);
			if (s[p].size() == 0){
				mx1(p) = mx2(p) = {1e18, 0};
			}
			else{
				pli mx = *s[p].begin();
				mx1(p) = mx;
				mx2(p) = mx1(p);
				mx2(p).fir -= l;
			}
			return;
		}
		int mid = l + r >> 1;
		if (x <= mid) del(ls(p), l, mid, x, k);
		else del(rs(p), mid + 1, r, x, k);
		mx1(p) = min(mx1(ls(p)), mx1(rs(p)));
		mx2(p) = min(mx2(ls(p)), mx2(rs(p)));
	}
}
	void Purgatory(){
		cin >> n >> m;
		for (int i = 0;i <= n;i++) ans[i] = 1e18;
		ll sum = 0;
		for (int i = 1;i < n;i++){
			int u, v, w;
			cin >> u >> v >> w;
			G[u].emplace_back(v, w);
			G[v].emplace_back(u, w);
			sum += w * 2;
		}
		dfs2(1, 0);
		for (int i = 1;i <= n;i++){
			auto vec = G[i];
			G[i].clear();
			t3::clear();
			for (auto [v, w] : vec){
				t3::ins(t3::rt, 1, 1e9, w, {-mxd[v] + dis[v], v});
			}
			int ls = 0;
			for (int o = 0;o < vec.size();o++){
				pli r1 = t3::query(t3::rt, 1, 1e9, 1, ls, 1);
				pli r2 = t3::query(t3::rt, 1, 1e9, ls + 1, 1e9, 2);
				r2.fir += ls;
				int p;
				if (r2.fir < r1.fir){
					p = r2.sec;
					ls = tw[p];
				}
				else{
					p = r1.sec;
				}
				t3::del(t3::rt, 1, 1e9, tw[p], {-mxd[p] + dis[p], p});
				G[i].emplace_back(p, tw[p]);
			}
		}
		dfs(1, 0);
		t1.build(1, 1, tot);
		t2.build(1, 1, tot);
		for (int o = 0;o < min((int)lf.size(), m);o++){
			ll mx = 0;
			int p = -1;
			int op = 0;
			if (t1.mx2[1] > t2.mx2[1]){
				mx = t1.mx2[1];
				p = t1.mp2[1];
				op = 1;
			}
			else{
				mx = t2.mx2[1];
				p = t2.mp2[1];
			}
			p = rnk[p];
			if (mx <= 0) break;
			sum -= mx;
			vis[p] = 1;
			int x;
			int tp = p;
			t1.del(1, dfn[p]);
			t2.del(1, dfn[p]);
			while (1){
				x = p;
				p = fa[p];
				if (!p) break;
				if (vis[p]) break;
				vis[p] = 1;
				lc[p] = x;
				for (auto [v, w] : G[p]){
					if (v == x) continue;
					t1.add(1, dfn[v], dfr[v], 0, w - tw[x] - dis[v]);
					t2.add(1, dfn[v], dfr[v], 0, -dis[v]);
				}
			}
			if (op && p){
				t1.add(1, dfr[x] + 1, dfr[p], tw[lc[p]] - tw[x], -1e18);
				lc[p] = x;
			}
			ans[o + 1] = sum;
		}
		for (int i = 1;i <= m;i++) ans[i] = min(ans[i], ans[i - 1]);
		for (int i = 1;i <= m;i++) cout << ans[i] << '\n';
	}
}
signed main(){
	int T = 1;
	while (T--) Pinball::Purgatory();
	return 0;
}
```
