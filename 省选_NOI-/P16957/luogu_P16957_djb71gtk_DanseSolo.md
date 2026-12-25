首先膜拜一下 SCCPC 2026 大佬 [@ACehomoxue](https://www.luogu.com.cn/user/729457)，直接爆切全场。

以下论述如若不明确说明均以 $1$ 节点为根。

### 修改

假设交换节点 $a_x$ 与 $a_{x+1}$ 的访问顺序，由于二者顺序相邻，故仅会对这两点组成的二元组产生 $+1,0,-1$ 影响而不会对与其他节点组成的二元组产生影响。分三类情况讨论对 $f_r(a)$ 的影响：

- 当 $a_x,a_{x+1}$ 不存在祖先关系时：

  $\forall r \in sub(a_x)$，$f_r(a) + 1$；$\forall r \in sub(a_{x+1})$，$f_r(a) - 1$。

- 当 $a_x \in sub(a_{x+1})$ 时：

  $\forall r \in sub(a_x)$，$f_r(a) + 1$；$\forall r \in \complement_V{sub(a_{x+1})}$，$f_r(a) - 1$。

- 当 $a_{x+1} \in sub(a_x)$ 时：

  $\forall r \in \complement_V{sub(a_x)}$，$f_r(a) + 1$；$\forall r \in sub(a_{x+1})$，$f_r(a) - 1$。

原因显然，请读者自行领悟。

考虑到修改的时间复杂度需等于或低于 $O(\log n)$，于是可以在 DFS 序上进行操作以快速寻找子树，并维护一个支持区间加和区间查询最小值的线段树即可。

### 初状态

首先用树状数组维护树上逆序对的形式以 $O(n \log n)$ 的时间复杂度得到 $f_1(a)$。

接下来思考如何得到相邻节点的答案。假设已知父节点 $u$ 的答案 $f_u(a)$，现求其子节点 $v$ 的答案 $f_v(a)$。可以发现，根节点从 $u$ 变为 $v$，断开的二元组为 $\left\{(u,p)|p \in sub(v)\right\}$，新建的二元组为 $\left\{(v,p)|p \in \complement_V{sub(v)}\right\}$，其贡献等于 $w_v-1-k$，其中 $w_v$ 为 $v$ 的访问序数，$k$ 为 $\left\{(v,p)|p \in sub(v)\right\}$ 产生的贡献。

现在的难点在于如何快速处理 $\left\{(s,p)|p \in sub(t)\right\}$ 的贡献。一种可行的方法是将所有询问离线并按 $s$ 的访问序数升序排序。对 DFS 序维护一个数组，按序在 $in_s$ 位上更改为 $1$ 表示已被添加过，这样一来当访问到 $s$ 时，数组内被标记的仅有比 $s$ 先访问的。树状数组统计子段被标记的数量即可。

### 代码

总时间复杂度 $O(n \log n + q \log n)$。需使用 `long long` 储存。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define LoveFurina ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define F(x, l, r) for(int x = l; x <= r; ++x)
#define B(x, r, l) for(int x = r; x >= l; --x)
#define pii pair<int, int>
#define mp make_pair
#define int long long
using namespace std;

const int N = 2e5 + 10;
const int Log = 21;
const int INF = 1e16;

int n, q;
int a[N], w[N]; 
vector<int> adj[N]; 

int dep[N]; 
int fa[N][Log]; 

int dfn[N << 1], idc; 
int in[N], out[N]; 

int calc_mem1[N << 1]; 
int each_mem[N]; 

bool added[N]; 
int calc_subtree[N << 1]; 
map<pii, int> cnt; 

struct Node {
	int p, top;
	inline friend bool operator < (const Node &a, const Node &b) {
		return w[a.p] < w[b.p]; 
	}
};
vector<Node> vec;

class BIT {
	public:
		inline int lowbit(int x) { 
			return x & -x;
		}
		
		inline void modify(int p, int k, int x[]) {
			for (int i = p; i <= (n << 1); i += lowbit(i)) x[i] += k;
		}
		
		inline int query(int p, int x[]) {
			int res = 0;
			for (int i = p; i; i -= lowbit(i)) res += x[i];
			return res;
		}
} bit;

inline void addedge(int u, int v) { 
	adj[u].push_back(v);
	adj[v].push_back(u); 
}

inline void dfs1(int u, int f) {
	dfn[in[u] = ++idc] = u;
	dep[u] = dep[f] + 1;
	
	fa[u][0] = f; F (i, 1, 20) fa[u][i] = fa[fa[u][i - 1]][i - 1];;
	if (u != 1) vec.push_back((Node){u, u}), vec.push_back((Node){f, u});
	
	bit.modify(w[u], 1, calc_mem1);
	each_mem[1] += bit.query(n, calc_mem1) - bit.query(w[u], calc_mem1);
	
	for (auto v : adj[u]) {
		if (v == f) continue;
		dfs1(v, u);
	}
	
	dfn[out[u] = ++idc] = u;
	bit.modify(w[u], -1, calc_mem1);
}

inline void dfs2(int u, int f) {
	if (u != 1) {
		int a_Subtreeb = cnt[mp(f, u)];
		int b_CvSubtreeb = w[u] - 1 - cnt[mp(u, u)];
		each_mem[u] = each_mem[f] - a_Subtreeb + b_CvSubtreeb;
	}
	
	for (auto v : adj[u]) {
		if (v == f) continue;
		dfs2(v, u);
	}
}

class SegmentTree {
	public:
		int t[N << 4];
		int tag[N << 4];
		
		inline void pushup(int o) {
			t[o] = min(t[o << 1], t[o << 1 | 1]);
		}
		
		inline void pushdown(int o, int l, int r) {
			if (l == r) return ;
			int ls = (o << 1), rs = (o << 1 | 1);
			
			if (tag[o]) {
				t[ls] += tag[o], t[rs] += tag[o];
				tag[ls] += tag[o], tag[rs] += tag[o];
				tag[o] = 0;
			} 
		}
		
		inline void build(int o, int l, int r) {
			if (l == r) {
				t[o] = each_mem[dfn[l]];
				return ;
			}
			
			int mid = l + r >> 1;
			build(o << 1, l, mid);
			build(o << 1 | 1, mid + 1, r);
			
			pushup(o);
		}
		
		inline void modify(int o, int l, int r, int L, int R, int k) {
			if (L <= l && r <= R) {
				t[o] += k, tag[o] += k;
				return ;
			} 
			
			pushdown(o, l, r);
			
			int mid = l + r >> 1;
			if (mid >= L) modify(o << 1, l, mid, L, R, k);
			if (mid < R) modify(o << 1 | 1, mid + 1, r, L, R, k);
			
			pushup(o);
		}
		
		inline int query(int o, int l, int r, int L, int R) {
			if (L <= l && r <= R) return t[o];
			
			pushdown(o, l, r);
			
			int mid = l + r >> 1, res = INF;
			if (mid >= L) res = min(res, query(o << 1, l, mid, L, R));
			if (mid < R) res = min(res, query(o << 1 | 1, mid + 1, r, L, R));
			
			return res;
		} 
} sgt;

inline int find_next(int u, int v) {
	if (dep[u] < dep[v]) swap(u, v);
	B (i, 20, 0) if (dep[fa[u][i]] > dep[v]) u = fa[u][i];
	return u;
} 

signed main() {
	LoveFurina;
	
	cin >> n >> q;
	F (i, 1, n) { 
		cin >> a[i]; 
		w[a[i]] = i;
	}
	F (i, 1, n - 1) { 
		int u, v; cin >> u >> v; 
		addedge(u, v);
	}
	
	dfs1(1, 0);
	sort(vec.begin(), vec.end());
	for (auto &h : vec) {
		int &p = h.p, &top = h.top;
		if (!added[p]) bit.modify(in[p], 1, calc_subtree), added[p] = 1;
		cnt[mp(p, top)] = p == top ? 
			max(0LL, bit.query(out[top] - 1, calc_subtree) - bit.query(in[top], calc_subtree)) :
			bit.query(out[top], calc_subtree) - bit.query(in[top] - 1, calc_subtree);
	}
	
	dfs2(1, 0);
	sgt.build(1, 1, n << 1);
	cout << sgt.query(1, 1, n << 1, 1, n << 1) << '\n';
	
	while (q--) {
		int x; cin >> x;
		int ax = a[x], bx = a[x + 1];
		swap(a[x], a[x + 1]);
		
		int nxt = find_next(ax, bx);
		if (in[ax] < in[bx] && out[bx] < out[ax]) {
			sgt.modify(1, 1, n << 1, in[bx], out[bx], -1);
			sgt.modify(1, 1, n << 1, 1, in[nxt] - 1, 1);
			sgt.modify(1, 1, n << 1, out[nxt] + 1, n << 1, 1);
		} 
		else if (in[bx] < in[ax] && out[ax] < out[bx]) {
			sgt.modify(1, 1, n << 1, in[ax], out[ax], 1);
			sgt.modify(1, 1, n << 1, 1, in[nxt] - 1, -1);
			sgt.modify(1, 1, n << 1, out[nxt] + 1, n << 1, -1);
		}
		else {
			sgt.modify(1, 1, n << 1, in[ax], out[ax], 1);
			sgt.modify(1, 1, n << 1, in[bx], out[bx], -1);
		}
		
		cout << sgt.query(1, 1, n << 1, 1, n << 1) << '\n';
	}
	
return 0;
}
```
:::
