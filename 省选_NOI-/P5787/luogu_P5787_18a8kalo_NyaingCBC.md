老经典，老好用的一个算法了。

线段树分治经常用来处理在某一段时间内修改的不易回退的问题。比如动态图的二分图判定，也就是这道题。

二分图判定有多种方法，常见的有染色法和并查集法。染色法因为图是动态的而难以维护，反观并查集则有较多的变种，因此我们选择从并查集判定二分图的角度入手解决这道题目。

对于只有插入边的操作，这个问题是简单的。现在的问题是我们需要尝试支持删边操作就可以了。然而，我们发现这很困难，虽然可做。

这就引出了线段树分治的核心思路：既然删除难，那我是不是可以选择不删除？

### 线段树分治的思想

我们按照时间建立一颗线段树，每一个节点存储的是**完全覆盖当前区间的操作**。

说起来简单，做起来也似乎不难。我们考虑对时间轴建立一颗线段树。每一个叶子节点对应一个时间区间内全部都有的修改操作。最后在求解的时候我们记录好当前位置的状态，然后递推下去求解，回溯时将做的修改无效化。

没错，这就是线段树分治的核心玩法。具体流程如下：

1. 对整个时间序列建立一颗线段树。
2. 将操作插入线段树，插入的区间就是操作有效的区间。
3. 所有操作插入完成之后，从根节点开始递推求解。
4. 每一步，先将当前的状态记录好，然后递推求解下一层，回溯时恢复状态。
5. 到达边界条件时或有查询时记录答案。

其中回溯时恢复状态，常见的做法有直接存储状态，回来时覆写和存储修改，回来时撤销两种。

### 这道题的应用

显然在这道题当中，我们只能选择第二种。那你又问了：你这不是还要撤销吗？难撤销的问题没解决啊！

其实我们不难发现，如果某一次我们合并失败了，那也就意味着这一整个时间段内这个图恒不是一个二分图。因为同一时间段内不涉及撤销操作。

因此我们可以使用可撤销并查集依次进行合并，合并成功就记录一次合并操作，准备后面撤销。如果合并失败就直接将当前时间段内的答案标记为非二分图，并撤销当前时间段内所做的所有合并操作，直接回溯。

时间复杂度是容易分析的：一个询问会被拆成至多 $O(\log k)$ 个修改操作。总的时间复杂度就是 $O(\log k)\times O(\log n)\times m=O(m\log n\log k)$，其中的 $\log n$ 是按秩合并可撤销并查集的均摊复杂度。 

这其实并不麻烦。代码不算特别短，但是很好理解。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, m, k;
class rev_mer_ser_set {
	struct chg {
		int l, v; chg(int l = 0, int v = 0) : l(l), v(v) {};
	}; stack<chg>bk; stack<int>bs;
	int f[400005], h[400005];
	inline void back(const chg& cg) { h[f[cg.l]] -= cg.v; f[cg.l] = cg.l; }
	inline int find(int p) { return f[p] != p ? find(f[p]) : p; }
	inline void tmerge(int l, int r) {
		l = find(l); r = find(r);
		if (h[l] > h[r]) swap(l, r);
		bk.emplace(l, h[l] == h[r]);
		f[l] = r; h[r] += (h[l] == h[r]);
	}
public:
	rev_mer_ser_set() {
		memset(f, 0, sizeof f); memset(h, 0, sizeof h);
	}
	inline void reset(int sz) {
		for (int i = 1; i <= sz; ++i) h[f[i] = i] = 1;
	}
	inline bool merge(int l, int r) {
		int tl = find(l), tr = find(r);
		if (tl == tr) return 0;
		tmerge(l, r + n); tmerge(l + n, r);
		return 1;
	}
	inline void pre_back() { bs.emplace(bk.size()); }
	inline void rol_back() {
		while (bk.size() > bs.top()) back(bk.top()), bk.pop();
		bs.pop();
	}
}rmss;
class seg_tree {
	struct node {
		struct edge {
			int l, r; edge(int l = 0, int r = 0) :l(l), r(r) {};
		}; vector<edge>cg; int l = 0, r = 0;
		inline void ins(int l, int r) { cg.emplace_back(l, r); }
	}re[100005 << 4];
public:
	inline void build(int l, int r, int p) {
		re[p].l = l; re[p].r = r;
		if (l == r) return;
		build(l, (l + r >> 1), p << 1);
		build((l + r >> 1) + 1, r, p << 1 | 1);
	}
	inline void ins(int tl, int tr, int pl, int pr, int p) {
		if (tl > tr) return;
		if (re[p].l >= tl && re[p].r <= tr) return re[p].ins(pl, pr);
		if (tl <= re[p << 1].r) ins(tl, tr, pl, pr, p << 1);
		if (tr > re[p << 1].r) ins(tl, tr, pl, pr, p << 1 | 1);
	}
	inline void solve(int p) {
		bool cn = 1; rmss.pre_back();
		for (const node::edge& cp : re[p].cg)
			if (!rmss.merge(cp.l, cp.r)) {
				for (int i = re[p].l; i <= re[p].r; ++i) cout << "No\n";
				cn = 0; break;
			}
		if (cn)
			if (re[p].l == re[p].r) cout << "Yes\n";
			else solve(p << 1), solve(p << 1 | 1);
		rmss.rol_back();
	}
}sgt;
signed main() {
	ios::sync_with_stdio(0); cin >> n >> m >> k;
	sgt.build(1, k, 1); rmss.reset(n * 2);
	for (int i = 1, x, y, l, r; i <= m; ++i)
		cin >> x >> y >> l >> r, sgt.ins(l + 1, r, x, y, 1);
	sgt.solve(1);
}
```
