$S_i$ 的合并长得挺像并查集的合并的，连初值都一样，我们考虑用并查集维护每个集合。

统计答案时的 $\max([a \in S_i]A_a)$ 可以直接用动态开点的权值线段树合并维护。

难点在 $\max([b \not \in S_i]B_b)$，我们发现在线段树上的空节点才会对这个式子产生贡献，所以在每次上传答案时，都可以判左右儿子是否为空，用 st 表就可以 $O (1)$，总复杂度瓶颈在于合并，总点数为 $n \log n$，所以复杂度为 $O(n \log n)$。

注意一下这里的 $a \lt b$，所以上传时只能是左节点的 $\max a$ 加上右节点的 $\max b$。

```cpp
void pushup (int node, int l, int r) { 
	int ls = tree[node].ls, rs = tree[node].rs, mid = l + ((r - l) >> 1);
//	if (!ls) tree[ls].mb = Query (l, mid);
//	if (!rs) tree[rs].mb = Query (mid + 1, r);
	int lsb = ls ? tree[ls].mb : Query (l, mid), rsb = rs ? tree[rs].mb : Query (mid + 1, r);
	tree[node].ans = max ({tree[ls].ans, tree[rs].ans, tree[ls].ma + rsb});
	tree[node].ma = max (tree[ls].ma, tree[rs].ma);	
	tree[node].mb = max (lsb, rsb);
}
```

其实这里注释中的代码也可以通过。因为每棵线段树至少是一条长度 $\log n$ 的链，除了叶子节点外都不会有任意一个节点左右儿子都为空，就不会造成 $0$ 下标的重复调用。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

bool ST;

const int N = 5e5 + 5;
int cid, n, typ, tot, a[N], b[N];

int st[N][30], lg[N];
void init () {
	for (int i = 2; i <= n; ++i) lg[i] = lg[i >> 1] + 1;
	for (int i = 1; i <= n; ++i) st[i][0] = b[i];
	for (int j = 1; j <= 20; ++j) for (int i = 1; i + (1 << j) - 1 <= n; ++i) st[i][j] = max (st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
}

int Query (int x, int y) {
	int L = lg[y - x + 1];
	return max (st[x][L], st[y - (1 << L) + 1][L]);
} 

int rt[N];
struct SEG {
	int ls, rs, ma, mb, ans;
	SEG () { ma = mb = ans = -0x3f3f3f3f; }
} tree[N << 5];

void pushup (int node, int l, int r) { 
	int ls = tree[node].ls, rs = tree[node].rs, mid = l + ((r - l) >> 1);
//	if (!ls) tree[ls].mb = Query (l, mid);
//	if (!rs) tree[rs].mb = Query (mid + 1, r);
	int lsb = ls ? tree[ls].mb : Query (l, mid), rsb = rs ? tree[rs].mb : Query (mid + 1, r);
	tree[node].ans = max ({tree[ls].ans, tree[rs].ans, /*注意这里 a < b*/tree[ls].ma + rsb});
	tree[node].ma = max (tree[ls].ma, tree[rs].ma);	
	tree[node].mb = max (lsb, rsb);
}

void modify (int &node, int l, int r, int s) {
	if (!node) node = ++tot;
	if (l == r) {
		tree[node].ma = a[l];
		return ;
	}
	
	int mid = l + ((r - l) >> 1);
	if (s <= mid) modify (tree[node].ls, l, mid, s);
	else modify (tree[node].rs, mid + 1, r, s);
	pushup (node, l, r);
}

int merge (int x, int y, int l, int r) {
	if (!x || !y) return x + y;
	int mid = l + ((r - l) >> 1);
	tree[x].ls = merge (tree[x].ls, tree[y].ls, l, mid);
	tree[x].rs = merge (tree[x].rs, tree[y].rs, mid + 1, r);
	pushup (x, l, r);
	return x;
}

int fa[N];
int find (int x) { return fa[x] == x ? x : fa[x] = find (fa[x]); }

bool ED;

int main () {

	ios::sync_with_stdio (false);
	cin.tie (0); cout.tie (0);
	
	cerr << "[Memory] " << (&ED - &ST) / 1024 / 1024 << " MB\n";
	
	cin >> cid >> n >> typ;
	for (int i = 1; i <= n; ++i) cin >> a[i]; 
	for (int i = 1; i <= n; ++i) cin >> b[i]; 
	// 这里 modify 要在输入后再改，因为线段树 pushup 需要 b[i]。 
	init ();
	for (int i = 1; i <= n; ++i) {
		fa[i] = i;
		modify (rt[i], 1, n, i);
	}
	
	int lst = 0;
	for (int q = 1; q < n; ++q) {
		int x, y;
		cin >> x >> y;
		x = x ^ (lst * typ), y = y ^ (lst * typ);
		int fx = find (x), fy = find (y);
		fa[fy] = fx;
		rt[fx] = merge (rt[fx], rt[fy], 1, n);
		cout << (lst = max (0, tree[rt[fx]].ans)) << '\n';
	}
	
	return 0;
}
```
::::
