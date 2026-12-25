# P11024 [COTS 2020] 定序 Redoslijed

> 给出一个有 $n$ 个点的数轴，每个点有一个颜色 $c_i$，现给出一个这数轴上每个点的颜色，以及 $m$ 次操作。
>
> 每次操作形如 $l, r, c$，表示将下标从 $l$ 到 $r$ 的点染为 $c$ 颜色。
>
> 构造出一个长度恰好为 $m$ 操作顺序序列使得按此顺序操作后的数轴能够契合给出的状态。

染色覆盖问题启发我们倒着考虑，我们考虑什么样的操作是**当前状态**的最后一次操作（即形成该状态的前一步操作）。不妨设此操作为 $l, r, c$，那么在数轴上的 $l$ 到 $r$ 的颜色仅能为 $c$，因为若不为 $c$，则需要后面的操作来修改，但是这次操作是最后一次操作，不存在后面的操作。

现在我们找到了最后一次操作 $l, r, c$，考虑如何找前一次操作，因为最后一次操作会把 $l$ 到 $r$ 染为 $c$，那么我们就可以不再考虑前面的操作对 $l$ 到 $r$ 的影响，因为无论如何影响我们最后一次操作一定能将其染为正确的颜色。

所以接下来如何找前一次操作就明朗了。我们先将刚刚找到的操作 $l', r', c'$ 所覆盖的 $l', r'$，标记一下，表示这些点能染成任何颜色。操作 $l, r, c$ 能成为前一次操作的充要条件是 $l, r$ 内的点的染色不是 $c$ 就是被后面操作覆盖的（即被标记的）。重复这个过程我们就能找到一组解，若在某一步时找不到合法的最后一次操作则无解。

直接做显然会炸飞，我们可以将操作挂到线段树上来优化。具体地，在 $1$ 到 $n$ 上建一棵线段树，将一次操作 $l_i, r_i, c_i$ 拆为其所对应的区间 $l_i, r_i$ 在线段树上的最多 $\log n$ 个节点，统计一下每个点被哪些操作包含，每个操作所对应的区间还有几个不是纯色或 $-1$（记为 $cnt_i$）。**能成为最后一次操作**的操作所对应的节点在线段树上的区间要么全是 $c$，要么已被标记（这里我使用 $-1$ 标记）。考虑修改的过程，我们要已经确定了最后一次操作，现在要将这个操作所对应的区间 $l, r$ 赋值为 $-1$，然后一路 pushup 上去，发现有区间变为纯色或者全为 $-1$ 就将这些区间对应的操作的 $cnt \leftarrow cnt - 1$（我们可以直接遍历这个点上的所有操作，因为每个节点至多被改为纯色或 $-1$ 两次）若发现某个操作 $cnt$ 为 $0$ 就将他加入最后一次操作的队列中，等待删除。但是我们不能只修改线段树上的一个节点，因为这个节点所对应的子树中的节点中的操作的 $cnt$ 还没有被减掉。我们可以暴力递归子树，因为每个节点只会被修改为 $-1$ 一次。

::::info[AC 代码]

```cpp
#include<bits/stdc++.h>

using namespace std;

template <typename T> inline T read();
template <typename T> inline void write(T x);

struct op {int l, r, c;};

queue<int> q;

struct SegmentTree{
	static constexpr int max_length = 5e6 + 5;
	
	int cnt[max_length];
	vector<op> opt;
	
	struct node{
		int mn, mx, sta, lst;
		vector<int> v;
	} tr[max_length];
	
	inline bool InRange(int l, int r, int L, int R) { return l >= L && r <= R; }
	
	inline bool OutOfRange(int l, int r, int L, int R) { return r < L || l > R; }
	
	inline void init(vector<op> &v) {
		opt.reserve(v.size());
		for (auto &[l, r, c] : v) opt.emplace_back(l, r, c);
	}
	
	inline void pushup(int u, bool f1 = 1, bool f2 = 1) {
		if (f1) {
			if (tr[u << 1].mx == -1) tr[u].mx = tr[u << 1 | 1].mx;
			else if (tr[u << 1 | 1].mx == -1) tr[u].mx = tr[u << 1].mx;
			else tr[u].mx = max(tr[u << 1].mx, tr[u << 1 | 1].mx);
			if (tr[u << 1].mn == -1) tr[u].mn = tr[u << 1 | 1].mn;
			else if (tr[u << 1 | 1].mn == -1) tr[u].mn = tr[u << 1].mn;
			else tr[u].mn = min(tr[u << 1].mn, tr[u << 1 | 1].mn);
		}
		if (f2) {
			auto &[mn, mx, sta, L, v] = tr[u];
			int lst = sta;
			sta = (mx == mn) ? (mn == -1 ? -1 : 1) : 0;
			if (sta == lst || sta == 0) return;
			if (sta == -1) {for (int pos : v) if (lst == 0 || opt[pos].c != L) if (--cnt[pos] == 0) q.push(pos);}
			else if (sta == 1) {L = mn; for (int pos : v) if (opt[pos].c == mn) if (--cnt[pos] == 0) q.push(pos);}
		}
	}
	
	inline void build_init(int u, int l, int r, vector<int> &a) {
		if (l == r) return tr[u] = {a[l - 1], a[l - 1], 0, {}}, void();
		int mid = (l + r) >> 1;
		build_init(u << 1, l, mid, a); build_init(u << 1 | 1, mid + 1, r, a);
	}
	
	inline void build(int u, int l, int r) {
		if (l == r) return pushup(u, 0, 1);
		int mid = (l + r) >> 1;
		build(u << 1, l, mid); build(u << 1 | 1, mid + 1, r);
		pushup(u, 1, 1);
	}
	
	inline void update(int u, int l, int r, int L, int R, int pos) {
		if (InRange(l, r, L, R)) return tr[u].v.emplace_back(pos), ++cnt[pos], void();
		else if (!OutOfRange(l, r, L, R)) {
			int mid = (l + r) >> 1;
			update(u << 1, l, mid, L, R, pos); update(u << 1 | 1, mid + 1, r, L, R, pos);
		}
		return void();
	}
	
	inline void erase(int u, int l, int r) {
		if (tr[u].mx == -1) return;
		else if (l == r) {return tr[u].mx = tr[u].mn = -1, pushup(u, 0, 1);}
		else {
			int mid = (l + r) >> 1;
			erase(u << 1, l, mid); erase(u << 1 | 1, mid + 1, r);
			pushup(u, 1, 1);
		}
	}
	
	inline void clear(int u, int l, int r, int L, int R) {
		if (InRange(l, r, L, R)) return erase(u, l, r);
		else if (!OutOfRange(l, r, L, R)) {
			int mid = (l + r) >> 1;
			clear(u << 1, l, mid, L, R); clear(u << 1 | 1, mid + 1, r, L, R);
			pushup(u, 1, 1);
		}
	}
}sgt;

int main() {
	int n = read<int>(), m = read<int>(); vector<op> opt; opt.reserve(m); vector<int> v; v.reserve(n);
	for (int i = 1; i <= m; i++) opt.push_back({read<int>(), read<int>(), read<int>()});
	for (int i = 1; i <= n; i++) v.emplace_back(read<int>());
	sgt.init(opt); sgt.build_init(1, 1, n, v);
	for (int i = 0; i < m; i++) {
		auto &[l, r, c] = opt[i];
		sgt.update(1, 1, n, l, r, i);
	}
	sgt.build(1, 1, n); vector<int> ans; ans.reserve(m);
	while (ans.size() < m) {
		if (q.empty()) return puts("NE"), 0;
		int pos = q.front(); q.pop(); ans.emplace_back(pos + 1);
		auto &[l, r, c] = opt[pos];
		sgt.clear(1, 1, n, l, r);
	}
	if (ans.size() != m) return puts("NE"), 0;
	puts("DA");
	reverse(ans.begin(), ans.end());
	for (int &pos : ans) write(pos), putchar(' ');
	return 0;
}

template <typename T> inline T read() {
	T x = 0; bool f = 1;
	char c = getchar();
	while (c < '0' || c > '9') {if (c == '-') f = 0; c = getchar();}
	while (c >= '0' && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = getchar();
	return f ? x : -x;
}

template <typename T> inline void write(T x) {
	if (x < 0) x = -x, putchar('-');
	if (x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
```

::::
