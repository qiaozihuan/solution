**考察：点分树、线段树合并。**

第一问是 [P3320](https://www.luogu.com.cn/problem/P3320)，这里证明一下按照 dfn 排序是对的。

::::success[证明]
把属于 $A\cup\{n\}$ 的点称为关键点，那么就是让你求一个 MST 类的东西。

把那些不必要的点删掉，具体地，我们只保留关键点以及关键点间的路径。

发现剩下的子树是一棵虚树。而对于这棵虚树进行 dfs，恰好遍历了每条边两边，而这就是答案。
::::

但是我们不需要真的建出虚树，考虑到多了一些没用的点，关键点 dfn 的相对顺序是不变的。所以直接按照 dfn 把关键点排序，算树上距离加起来就行了。

考虑剩下的问题。

看到这应该是一道点分治题目。因为多组查询，想到点分树。

首先建出点分树。

假设当前点分治的分治子树为 $\mathcal{T}$，分治重心为 $\tau$，可以开权值线段树 $T_{\tau,d}$ 维护 $\mathcal{T}$ 中满足 $\text{dis}(\tau,u) = d$ 的所有点 $v$ 所对应的 $P_v$。

根据 [P6329](https://www.luogu.com.cn/problem/P6329) 的道理，我们知道点分树的树高是严格 $\log n$ 层的。也就是说，对于树上任意一个点 $u$，统计 $u$ 的分治重心 $\tau$ 至多 $\log n$ 个。也就是说上述的 $(\tau, d)$ 二元组至多 $n\log n$ 个，故我们需要开 $n\log n$ 棵线段树，且总节点数是 $n\log^2 n$ 级别的。

但是这样做会有算重的情况，对于点分树上的一对父子 $(u,\text{fa}_u)$，直接统计经过 $u,\text{fa}_u$ 的路径，可能会算上 $u \rarr \text{fa}_u \rarr u$ 的路径，非法。处理也很简单，再开 $n\log n$ 棵权值线段树，$T'_{u,d}$ 表示**与 $\text{fa}_u$ 距离为 $d$** 的所有点 $v$ 所对应的 $P_v$，用以去除这种非法贡献。在查询跳点分树时，我们可以使用线段树合并把贡献加起来，全部合到一棵线段树 $R$ 上，然后在 $R$ 上做线段树二分。

我一开始想的就是这个时间 $O(n\log^2n + q\log^3n)$ 的做法，被卡了。

发现合并本身就是在二分，且直接合并可能会合一些二分根本用不到的结点，所以合并后再线段树二分是非常不明智的。因为点分树树高，单次查询至多合并 $\log n$ 棵线段树，想到 [P2617](https://www.luogu.com.cn/problem/P2617) 中，暴力维护被合并线段树根的写法，二分的 $\log$ 就被去掉了。


时间复杂度 $O(n\log^2 n + q\log^2 n)$，空复杂度 $O(n\log^2 n)$。

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
// #define MSOD

using namespace std;
using ll = long long;

constexpr ll N = 1e5 + 5;

int n, k, q;
int RG[N], P[N], A[N], P1[N];
vector<int> G[N];

int stt, tot;
int tmp[N];
vector<int> rt[N], rt1[N];
int sm[N * 600], ls[N * 600], rs[N * 600];
void upd(int &p, int pl, int pr, int pos, int d) {
	if(!p) p = ++ tot;
	sm[p] += d;
	if(pl == pr) return;
	int mid = (pl + pr) >> 1;
	if(pos <= mid) upd(ls[p], pl, mid, pos, d);
	else upd(rs[p], mid + 1, pr, pos, d);
	sm[p] = sm[ls[p]] + sm[rs[p]];
	return;
}
int qry(int p, int pl, int pr, int l, int r) {
	if(!p) return 0;
	if(l <= pl && pr <= r) return sm[p];
	int mid = (pl + pr) >> 1, res = 0;
	if(l <= mid) res += qry(ls[p], pl, mid, l, r);
	if(r > mid) res += qry(rs[p], mid + 1, pr, l, r);
	return res;
}
int kth(int pl, int pr, int k) {
	if(pl == pr) {return pl;}
	ll sml = 0, smr = 0;
	for(int i = 1 ; i <= stt ; i ++) sml += sm[ls[tmp[i]]], smr += sm[rs[tmp[i]]];
	if(sml + smr < k) return -1;
	int mid = (pl + pr) >> 1;
	if(sml >= k) {
		for(int i = 1 ; i <= stt ; i ++) tmp[i] = ls[tmp[i]];
		return kth(pl, mid, k);
	} else {
		for(int i = 1 ; i <= stt ; i ++) tmp[i] = rs[tmp[i]];
		return kth(mid + 1, pr, k - sml);
	}
}

int gt;
int dep[N], dfn[N], fa[N][20];
void dfs(int u, int d) {
	fa[u][0] = d, dfn[u] = ++ gt;
	for(auto v : G[u]) {
		if(v != d) dep[v] = dep[u] + 1, dfs(v, u);
	}
	return;
}
int lca(int u, int v) {
	if(dep[u] < dep[v]) swap(u, v);
	for(int i = 19 ; i >= 0 ; i --) {
		if(fa[u][i] && dep[fa[u][i]] >= dep[v]) u = fa[u][i];
	}
	if(u == v) return u;
	for(int i = 19 ; i >= 0 ; i --) {
		if(fa[u][i] && fa[v][i] && fa[u][i] != fa[v][i]) u = fa[u][i], v = fa[v][i];
	}
	return fa[u][0];
}
int dis(int u, int v) {return dep[u] + dep[v] - 2 * dep[lca(u, v)];}

bool vis[N];
int cen;
int siz[N], mx[N];
vector<int> ds[N], ac[N];

void fndct(int u, int d, int all) {
	siz[u] = 1, mx[u] = 0;
	for(auto v : G[u]) {
		if(v != d && !vis[v]) {
			fndct(v, u, all);
			siz[u] += siz[v];
			mx[u] = max(mx[u], siz[v]);
			
		}
	}
	mx[u] = max(mx[u], all - siz[u]);
	if(!cen || mx[u] < mx[cen]) cen = u;
	return;
}
void getfa(int u, int f, int d) {
	ds[u].push_back(d);
	ac[u].push_back(cen);
	siz[u] = 1;
	for(auto v : G[u]) {
		if(v != f && !vis[v]) {
			getfa(v, u, d + 1);
			siz[u] += siz[v];
		}
	}
	return;
}
void calc(int u, int all) {
	cen = 0;
	fndct(u, 0, all);
	u = cen;
	vis[u] = true;
	getfa(u, 0, 0);
	rt[u].resize(mx[u] + 2);
	rt1[u].resize(all + 2);
	for(auto v : G[u]) {
		if(!vis[v]) calc(v, siz[v]);
	}
	return;
}


void TEST() {
	cin>>n>>k>>q;
	n ++, k ++;
	for(int i = 1 ; i <= n ; i ++) cin>>P[i], P1[i] = P[i];
	for(int i = 1 ; i < k ; i ++) cin>>A[i], A[i] ++;
	for(int i = 1 ; i < n ; i ++) {
		int u, v;
		cin>>u>>v;
		u ++, v ++;
		G[u].push_back(v), G[v].push_back(u);
	}
	A[k] = n;
	sort(P1 + 1, P1 + n + 1, less<int>());
	for(int i = 1 ; i <= n ; i ++) P[i] = lower_bound(P1 + 1, P1 + n + 1, P[i]) - P1, RG[P[i]] = i;
	dfs(1, 0);
	for(int j = 1 ; j < 20 ; j ++) {
		for(int i = 1 ; i <= n ; i ++) {
			fa[i][j] = fa[fa[i][j - 1]][j - 1];
		}
	}
	sort(A + 1, A + k + 1, [&](int u, int v) -> bool{return dfn[u] < dfn[v];});
	calc(1, n);
	for(int i = 1 ; i <= n ; i ++) reverse(begin(ds[i]), end(ds[i])), reverse(begin(ac[i]), end(ac[i]));
	for(int u = 1 ; u <= n ; u ++) {
		for(int i = 0 ; i < (int)ds[u].size() ; i ++) {
			if(i != 0) {
				upd(rt1[ac[u][i - 1]][ds[u][i]], 1, n, P[u], -1);
			}
			upd(rt[ac[u][i]][ds[u][i]], 1, n, P[u], 1);
		}
	}
	
	while(q --) {
		int op;
		cin>>op;
		if(op == 1) {
			ll res = 0;
			for(int i = 1 ; i < k ; i ++) res += dis(A[i], A[i + 1]);
			res += dis(A[1], A[k]);
			cout<<(res >> 1) + 1<<endl;
		} else {
			int u, d, r;
			cin>>u>>d>>r;
			u ++;
			stt = 0;
			for(int i = 0 ; i < (int)ds[u].size() ; i ++) {
				if(ds[u][i] > d) {continue;}
				if(d - ds[u][i] < (int)rt[ac[u][i]].size()) {
					tmp[++ stt] = rt[ac[u][i]][d - ds[u][i]];
				}
				if(i != 0 && d - ds[u][i] < (int)rt1[ac[u][i - 1]].size()) {
					tmp[++ stt] = rt1[ac[u][i - 1]][d - ds[u][i]];
				}
			}
			cout<<RG[kth(1, n, r)] - 1<<endl;
		}
	}
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::

::::warning[实现提示]
- 用 map 维护线段树根的编号极慢，可以精确求出每个点可能的距离 $d$ 的数量，开一个长度为 $d + 1$ 的 vector 代替。
- 倍增数组放到 dfs 里预处理会很慢。
- 不要试图把线段树的修改操作放在点分治中进行，非常慢。
- 0-index。
::::
