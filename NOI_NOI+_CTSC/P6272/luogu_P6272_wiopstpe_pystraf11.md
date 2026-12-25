# Description
定义一个滚木为：$0$ 或者两个滚木构成的 pair。

对于两个滚木，定义 $0=0$，且若 $x_l=y_l,x_r=y_r$，认为 $(x_l,y_l)=(x_r,y_r)$。

定义 $0<(x,y)$，且若 $x_l<y_l$ 或 $x_l=y_l$ 且 $x_r<y_r$，认为 $(x_l,y_l)<(x_r,y_r)$。

维护 $n$ 个滚木 $a_1\sim a_n$，初始为 $0$，$q$ 次操作分两种：

- $1\;l\;r\;x$：赋值 $a_x\gets (a_l,a_r)$。

- $2\;l\;r$：查询 $a_l\sim a_r$ 中最大滚木的下标，若有多个取最小的。

# Limitations
$1\le n\le 10^5$

$1\le q\le 5\times 10^5$

$1\le l,r,k\le n$

$1\text{s},125\text{MB}$

# Solution
动态标号法板子。如果能把每种滚木映射成一个数，这样就可以直接比较。

我们开一棵 BST，每个节点对应一种滚木，节点上维护值区间 $[L,R]$，权值赋为 $M=(L+R)/2$，左右儿子分别对应 $[L,M],[M,R]$，显然权值满足 BST 的性质，注意整数不够用，要用小数赋权。

由于树过高会导致精度不够，考虑怎么保持平衡，用 Splay 等平衡树维护需要旋转，不好维护。可以用替罪羊树，每次插入一个滚木后，如果 $\alpha\times\text{siz}_u\le\max \text{siz}_\text{son}$，那么把 $u$ 的子树拍平然后重构，重构时容易维护权值，常数也比较小。

每次修改后，记下 $a_i$ 对应滚木在平衡树上的节点 $p_i$，然后用线段树维护即可。

复杂度 $O(q\log n+q\log q)$，注意实现时的常数。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

constexpr int N = 5e5 + 5;
constexpr f8 alpha = 0.75;

int bel[N]; f8 hs[N];
struct Node {
	int l, r;
	bool operator<(const Node &oth) const { return hs[l] < hs[oth.l] || (hs[l] == hs[oth.l] && hs[r] < hs[oth.r]); }
	bool operator==(const Node &oth) const { return l == oth.l && r == oth.r; }
};

namespace tree {
	int tot, son[N][2], siz[N]; Node val[N]; vector<int> p;
	void pushup(int u) { siz[u] = siz[son[u][0]] + siz[son[u][1]] + 1; }
	int newnode(Node v) { tot++, siz[tot] = 1, val[tot] = v; return tot; }
	bool balance(int u) { return alpha * siz[u] > max(siz[son[u][0]], siz[son[u][1]]);}
	void flatten(int u) { if (!u) return; flatten(son[u][0]), p.push_back(u), flatten(son[u][1]); }
	int dfs(int l, int r, f8 L, f8 R) {
		if (l > r) return 0; const int mid = (l + r) / 2; const f8 MID = (L + R) / 2; hs[p[mid]] = MID;
		son[p[mid]][0] = dfs(l, mid - 1, L, MID); son[p[mid]][1] = dfs(mid + 1, r, MID, R);
		pushup(p[mid]); return p[mid];
	}
	void refact(int &u, f8 L, f8 R) { p.clear(), flatten(u), u = dfs(0, (int)p.size() - 1, L, R); }
	int insert(int &u, Node v, f8 L, f8 R) {
		const f8 MID = (L + R) / 2;
		if (!u) { u = newnode(v); hs[u] = MID; return u; }
		if (val[u] == v) return u;
		siz[u]++; int ret = (v < val[u]) ? insert(son[u][0], v, L, MID) : insert(son[u][1], v, MID, R);
		if (!balance(u)) refact(u, L, R); return ret;
	}
}

namespace seg {
	#define ls (u << 1)
	#define rs (u << 1 | 1)
	int mx[N];
	void modify(int u, int l, int r, int x) {
		if (l == r) { mx[u] = x; return; }
		const int mid = (l + r) / 2;
		if (x <= mid) modify(ls, l, mid, x); else modify(rs, mid + 1, r, x);
		mx[u] = (hs[bel[mx[ls]]] >= hs[bel[mx[rs]]]) ? mx[ls] : mx[rs];
	}
	
	int query(int u, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return mx[u];
		const int mid = (l + r) / 2;
		if (qr <= mid) return query(ls, l, mid, ql, qr);
		if (ql > mid) return query(rs, mid + 1, r, ql, qr);
		int L = query(ls, l, mid, ql, qr), R = query(rs, mid + 1, r, ql, qr);
		return (hs[bel[L]] >= hs[bel[R]]) ? L : R;
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	int rt = 0; rt = tree::insert(rt, {0, 0}, 0, 1);
	for (int i = 0; i < n; i++) bel[i] = rt;
	for (int i = 0; i < n; i++) seg::modify(1, 0, n - 1, i);

	for (int i = 0; i < q; i++) {
		char c; int l, r;
		cin >> c >> l >> r, l--, r--;
		if (c == 'Q') cout << seg::query(1, 0, n - 1, l, r) + 1 << '\n';
		else {
			int x; cin >> x, x--;
			bel[x] = tree::insert(rt, {bel[l], bel[r]}, 0, 1);
			seg::modify(1, 0, n - 1, x);
		}
	}
	return 0;
}
```
::::
