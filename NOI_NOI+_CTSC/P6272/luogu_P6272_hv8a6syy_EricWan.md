原来古代也有滚木题。

分析复杂度的时候认为 $n$ 和 $m$ 同阶。

滚木定义为木棍或两个滚木的有序组，滚木的大小的比较定义为先比左边再比右边，木棍最小。单点修改、区间 $\max$ 查询、根据已经有的两个滚木生成新滚木。

比较显然的做法是用线段树维护原数组，用平衡树维护全部出现过的滚木。线段树节点需要把两个儿子进行比较并把较大的一个作为自己的元素，对于比较两个滚木，我们只需要看它们在平衡树上的顺序，插入新的滚木可以理解为二分出插入的位置然后更新平衡树，比较时有新滚木参与可以按定义先后比较两个儿子，因为新滚木的儿子的位置是确定的，这样就有 $O(n\log^2n)$ 的做法了。没写，但是盲猜卡卡能过。

换一种理解方法，比较在平衡树上的顺序可以看成比较平衡树的根向它们走的路的字典序，如果我们用 treap 之类插入新滚木会导致一大堆滚木的从根来的路径改变，就需要在比较时处理出这个路径，如果根到每一个已经生成了的滚木的路径不变，我们显然可以在一个整型内记录这个路径进行比较（这是这个题的重点）。所以拉出最基本的二叉查找树，不考虑平衡，那么加入的新节点一定是叶子，其他滚木对应的路径不会改变。这样就有 30 分了。

```cpp
node *insert(node *r, int id, u64 path, int dep) {
	if (!r) {
		e[id].pos = new_node(id);
		e[id].v = path;
		return e[id].pos;
	}
	if (cmp(id, r->t)) {
		r->ls = insert(r->ls, id, path - (1ull << dep), dep - 1);
	} else {
		r->rs = insert(r->rs, id, path | (1ull << dep), dep - 1);
	}
	r->sz = (r->ls ? r->ls->sz : 0) + (r->rs ? r->rs->sz : 0) + 1;
	return r;
}
```

但是这样显然树会失衡，考虑使用替罪羊树，然后就做完了。替罪羊树的深度是 $O(\log n)$ 的，它的优点是插入单独一个节点时均摊改变位置的元素数量少，这就降下来实时预处理每个节点对应的路径的复杂度了。总时间复杂度是 $O(n\log n\lceil\frac{\log n}w\rceil)$，也就是 $O(n\log n)$。我写的常数比较大，不知道为啥。

```cpp
#define MAXN 1000005
int n, m;
map<pair<int, int>, int> mp;
namespace BST {
	struct node {
		node *ls, *rs;
		int t, sz;
	};
}
struct ele {
	int l, r;
	BST::node *pos;
	u64 v;
} e[MAXN];
int ele_cnt, a[MAXN];
bool cmp(int x, int y) {
	if (y == 0) return 0;
	if (x == 0) return 1;
	return e[e[x].l].v < e[e[y].l].v || (e[e[x].l].v == e[e[y].l].v && e[e[x].r].v < e[e[y].r].v);
}
namespace BST {
	node pool[MAXN], *root;
	int trash[MAXN], trash_top;
	node *new_node(int id = 0) {
		pool[trash[trash_top]] = {nullptr, nullptr, id, 1};
		return pool + trash[trash_top++];
	}
	node *new_node(node *ls, node *rs, int id = 0) {
		pool[trash[trash_top]] = {ls, rs, id, (ls ? ls->sz : 0) + (rs ? rs->sz : 0) + 1};
		return pool + trash[trash_top++];
	}
	void free_node(node *t) {
		trash[--trash_top] = t - pool;
	}
	int rebuild_a[MAXN], rebuild_a_top;
	void flatten(node *r) {
		if (!r) return;
		flatten(r->ls);
		rebuild_a[rebuild_a_top++] = r->t;
		flatten(r->rs);
		free_node(r);
	}
	node *rebuild(int l, int r, u64 path, int dep) {
		if (l > r) {
			return nullptr;
		}
		if (l == r) {
			e[rebuild_a[l]].pos = new_node(rebuild_a[l]);
			e[rebuild_a[l]].v = path;
			return e[rebuild_a[l]].pos;
		}
		int mid = (l + r) >> 1;
		node *ls = rebuild(l, mid - 1, path - (1ull << dep), dep - 1);
		node *rs = rebuild(mid + 1, r, path | (1ull << dep), dep - 1);
		e[rebuild_a[mid]].pos = new_node(ls, rs, rebuild_a[mid]);
		e[rebuild_a[mid]].v = path;
		return e[rebuild_a[mid]].pos;
	}
	node *insert(node *r, int id, u64 path, int dep) {
		if (!r) {
			e[id].pos = new_node(id);
			e[id].v = path;
			return e[id].pos;
		}
		if (cmp(id, r->t)) {
			r->ls = insert(r->ls, id, path - (1ull << dep), dep - 1);
		} else {
			r->rs = insert(r->rs, id, path | (1ull << dep), dep - 1);
		}
		r->sz = (r->ls ? r->ls->sz : 0) + (r->rs ? r->rs->sz : 0) + 1;
		if (max(r->ls ? r->ls->sz : 0, r->rs ? r->rs->sz : 0) > (((r->sz << 1) + r->sz) >> 2)) {
			rebuild_a_top = 0;
			flatten(r);
			return rebuild(0, rebuild_a_top - 1, path, dep);
		}
		return r;
	}
}
namespace SGT {
	int maxp[MAXN];
	void build(int id, int l, int r) {
		maxp[id] = l;
		if (l == r) {
			return;
		}
		int mid = (l + r) >> 1;
		build(id << 1, l, mid);
		build(id << 1 | 1, mid + 1, r);
	}
	void update(int id, int l, int r, int x) {
		if (l == r) {
			maxp[id] = l;
			return;
		}
		int mid = (l + r) >> 1;
		if (x <= mid) {
			update(id << 1, l, mid, x);
		} else {
			update(id << 1 | 1, mid + 1, r, x);
		}
		if (cmp(a[maxp[id << 1]], a[maxp[id << 1 | 1]])) {
			maxp[id] = maxp[id << 1 | 1];
		} else {
			maxp[id] = maxp[id << 1];
		}
	}
	int query(int id, int l, int r, int ql, int qr) {
		if (l >= ql && r <= qr) {
			return maxp[id];
		}
		int mid = (l + r) >> 1;
		if (qr <= mid) {
			return query(id << 1, l, mid, ql, qr);
		}
		if (ql >= mid + 1) {
			return query(id << 1 | 1, mid + 1, r, ql, qr);
		}
		int ansl = query(id << 1, l, mid, ql, qr);
		int ansr = query(id << 1 | 1, mid + 1, r, ql, qr);
		if (cmp(a[ansl], a[ansr])) {
			return ansr;
		} else {
			return ansl;
		}
	}
}
signed main() {
	for (int i = 1; i < MAXN; i++) {
		BST::trash[i] = i;
	}
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	e[0].pos = BST::root = BST::new_node(0);
	e[0].v = 1ull << 63;
	SGT::build(1, 1, n);
	char op;
	int l, r, k;
	while (m--) {
		cin >> op >> l >> r;
		if (op == 'C') {
			cin >> k;
			if (!mp.count({a[l], a[r]})) {
				mp[{a[l], a[r]}] = ++ele_cnt;
				e[ele_cnt].l = a[l];
				e[ele_cnt].r = a[r];
				BST::root = BST::insert(BST::root, ele_cnt, 1ull << 63, 62);
				// cout << pii(a[l], a[r]) spc e[ele_cnt].v << endl;
			}
			a[k] = mp[{a[l], a[r]}];
			SGT::update(1, 1, n, k);
		} else {
			cout << SGT::query(1, 1, n, l, r) << '\n';
		}
	}
	cout.flush();
	return 0;
}
```
