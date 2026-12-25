## Analysis

这道题要求实现一个数据结构，用于处理一下一系列对整数序列的操作：

- 给定范围内的元素加值；
- 反转子序列；
- 旋转子序列；
- 插入或删除元素；
- 查询子序列中的最小值。

看到序列操作，首先想到线段树或分块。但是这里有一个非常麻烦的操作，反转子序列。那就不得不提到另一个处理序列的数据结构——文艺平衡树。我们直接拿无旋 Treap 冲。

普通无旋 Treap 维护的是一棵对于值的二叉搜索树。如果想要维护区间，我们就按下标维护二叉搜索树，这样这棵树中序遍历就是原来的序列，可以支持以下操作：

- **高效查询范围最小值**；
- **高效更新区间的值**（例如给区间加值、反转、旋转等）；
- **动态插入和删除元素**。

这里还需要一个技巧，在线段树中使用到的，就是懒标记。用来实现对区间的更新操作，使得这些操作能在对数时间内完成，而不是直接遍历整个区间。

## Details

1. **ADD**：
   该操作的目的是将值 $D$ 加到子区间 $[x, y]$ 中的每个元素上。使用懒标记 `tagAdd` 来实现区间加值，只在需要时才进行更新（即在查询或者其他操作时）。
2. **REVERSE**：
   该操作反转子区间 $[x, y]$ 的元素。通过懒标记 `tagRev` 来标记需要反转的区间，在需要时再进行反转。
   :::::info[Notice]
   实际上，`tagRev` 和 `tagAdd` 互不干扰，也就是说，其中一个修改对另一个不会产生任何影响。如果你做过[【模板】线段树 2](https://www.luogu.com.cn/problem/P3373)，你就会发现处理两个懒标记会有互相干扰的时候，那么就要想清楚优先级了。
   :::::
4. **REVOLVE**：
   该操作将子区间 $[x, y]$ 旋转 $T$ 次。这个操作实际上就是把一个子串分裂成两段，在交换顺序拼回去。首先对区间进行分裂，然后反过来合并就可以了。
5. **INSERT**：
   该操作将元素 $P$ 插入到位置 $x$ 之后。通过在 $x$ 位置分裂，再加入元素并合并。
6. **DELETE**：
   该操作删除位置 $x$ 的元素。通过在 $x-1$ 以及 $x$ 位置分裂，扣掉中间的值再把左右两边合起来。
7. **MIN**：
   该操作查询子区间 $[x, y]$ 中的最小值。由于每个节点都维护了区间的最小值，因此可以通过懒标记和合并操作高效地查询最小值。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <random>
#include <chrono>
#include <climits>
#include <stack>

using uint = unsigned int;
using ll = long long int;

static std::mt19937 rd(std::chrono::system_clock().now().time_since_epoch().count());

constexpr ll INF = LLONG_MAX;

#define lson tr[k].ls
#define rson tr[k].rs

struct FHQtreap {
private:
	struct Node {
		int ls, rs, sz, tagRev; uint key; ll min, val, tagAdd;
		Node () { ls = rs = sz = tagRev = tagAdd = key = val = 0; min = INF;}
	};
	
	int tot, root;
	std::vector <Node> tr;
	std::stack <int> rub;
	
	
	inline void applyRev (int k) { if (!k) return; std::swap(tr[k].ls, tr[k].rs); tr[k].tagRev ^= 1; }
	inline void applyAdd (int k, ll val) { if (!k) return; tr[k].min += val, tr[k].val += val, tr[k].tagAdd += val; }
	inline void pushUp (int k) { tr[k].sz = tr[lson].sz + tr[rson].sz + 1, tr[k].min = std::min({tr[lson].min, tr[rson].min, tr[k].val}); }
	
	inline void pushDown (int k) {
		if (!k) return;
		if (tr[k].tagRev) {
			tr[k].tagRev = 0;
			applyRev(lson);
			applyRev(rson);
		}
		if (tr[k].tagAdd) {
			applyAdd(lson, tr[k].tagAdd);
			applyAdd(rson, tr[k].tagAdd);
			tr[k].tagAdd = 0;
		}
	}
	
	inline int newNode (ll val) {
		int now = 0;
		
		if (rub.empty()) {
			now = ++tot;
			tr.push_back(Node());
		} else {
			now = rub.top(); rub.pop();
			tr[now] = Node();
		}
		
		tr[now].val = val;
		tr[now].min = val;
		tr[now].key = rd();
		tr[now].sz = 1;
		
		return now;
	}
	
	void split (int k, int& l, int& r, int sz) {
		pushDown(k);
		if (!k) { l = r = 0; return; }
		else if (tr[lson].sz < sz) { l = k; split(rson, rson, r, sz - tr[lson].sz - 1); }
		else { r = k; split(lson, l, lson, sz); }
		pushUp(k);
	}
	
	int merge (int l, int r) {
		if (!l || !r) return l | r;
		else if (tr[l].key <= tr[r].key) { pushDown(l); tr[l].rs = merge(tr[l].rs, r); pushUp(l); return l; }
		else { pushDown(r); tr[r].ls = merge(l, tr[r].ls); pushUp(r); return r; }
	}
public:
	FHQtreap () { tot = root = 0; tr.push_back(Node()); }
	inline void insert (int pos, ll val) { int x, y; split(root, x, y, pos); root = merge(x, merge(newNode(val), y)); }
	inline void remove (int pos) { int x, y, z; split(root, x, y, pos - 1); split(y, y, z, 1); if (y) rub.push(y); root = merge(x, z); }
	inline void pushBack (ll val) { root = merge(root, newNode(val)); }
	
	inline void add (int l, int r, ll val) {
		int x, y, z;
		split(root, x, y, l - 1);
		split(y, y, z, r - l + 1);
		
		applyAdd(y, val);
		
		root = merge(x, merge(y, z));
	}
	
	inline void reverse (int l, int r) {
		int x, y, z;
		split(root, x, y, l - 1);
		split(y, y, z, r - l + 1);
		
		applyRev(y);
		
		root = merge(x, merge(y, z));
	}
	
	inline void revolve (int l, int r, int T) {
		int a, b, c, d;
		int len = r - l + 1;
		
		T %= len;
		
		split(root, a, b, l - 1);
		split(b, b, d, len);
		split(b, b, c, len - T);
		
		root = merge(a, merge(c, merge(b, d)));
	}
	
	inline ll getMin (int l, int r) {
		int x, y, z;
		split(root, x, y, l - 1);
		split(y, y, z, r - l + 1);
		
		ll ans = tr[y].min;
		
		root = merge(x, merge(y, z));
		return ans;
	}
} seq;

int n, q;

int main () {
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	
	std::cin >> n;
	
	for (int i = 1; i <= n; i++) {
		ll a; std::cin >> a;
		seq.pushBack(a);
	}
	
	std::cin >> q;
	while (q--) {
		std::string s; std::cin >> s;
		
		if (s == "ADD") {
			int l, r; ll val; std::cin >> l >> r >> val;
			seq.add(l, r, val);
		} else if (s == "REVERSE") {
			int l, r; std::cin >> l >> r;
			seq.reverse(l, r);
		} else if (s == "REVOLVE") {
			int l, r, T; std::cin >> l >> r >> T;
			seq.revolve(l, r, T);
		} else if (s == "INSERT") {
			int pos; ll val; std::cin >> pos >> val;
			seq.insert(pos, val);
		} else if (s == "DELETE") {
			int pos; std::cin >> pos;
			seq.remove(pos);
		} else if (s == "MIN") {
			int l, r; std::cin >> l >> r;
			std::cout << seq.getMin(l, r) << '\n';
		}
	}
	
	return 0;
}
```
