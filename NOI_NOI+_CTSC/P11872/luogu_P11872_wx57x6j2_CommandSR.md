## 题意

[link](https://www.luogu.com.cn/problem/P11872)

## 题解

考虑使用 01 Trie 维护这个序列。

记 $w_u$ 为 $u$ 到父节点的边的权值数量，即每加一个 $x$，$x$ 二进制拆分后对应路径权值加 $1$。

记 $val_u$ 为以 $u$ 为子树的异或和。

则可以 Pushup 维护这两个值。

```cpp
void Pushup(int rt) {
	tr[rt].w = tr[rt].val = 0;
	if (lc(rt)) tr[rt].w += tr[lc(rt)].w, tr[rt].val ^= (tr[lc(rt)].val << 1);
	if (rc(rt)) tr[rt].w += tr[rc(rt)].w, tr[rt].val ^= (tr[rc(rt)].val << 1) | (tr[rc(rt)].w & 1);
}
```

还需要一个 Insert 和 Erase 操作。一路递归下去，当递归到最大深度的时候加或减 $w_u$ 的值，然后一路 Pushup 上去。

对于操作三，直接输出 $val_1$。

对于操作二，加 $1$ 的过程就是把二进制最后的一段极长连续 $1$ 取反，可以一路交换左右儿子维护。

对于操作一，因为有全局区间加所以要打一个标记，每次操作把旧的值 Erase，然后把新的值 Insert 即可。

## Code

```cpp
// Problem: P11872
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 1e5 + 5;
namespace Trie {
#define lc(x) tr[x].ch[0]
#define rc(x) tr[x].ch[1]
	const int H = 25; // 开大一点便于全局 +1 时处理进位
	int tot = 0, root = 0;
	struct Node {
		int ch[2], val, w;
	} tr[N<<5];
	void Pushup(int rt) {
		tr[rt].w = tr[rt].val = 0;
		if (lc(rt)) tr[rt].w += tr[lc(rt)].w, tr[rt].val ^= (tr[lc(rt)].val << 1);
		if (rc(rt)) tr[rt].w += tr[rc(rt)].w, tr[rt].val ^= (tr[rc(rt)].val << 1) | (tr[rc(rt)].w & 1);
	}
	void Insert(int &rt, int x, int dep) {
		if (!rt) rt = ++tot;
		if (dep == H) { ++tr[rt].w; return; }
		Insert(tr[rt].ch[x & 1], x >> 1, dep + 1);
		Pushup(rt);
	}
	void Erase(int rt, int x, int dep) {
		if (dep == H) { --tr[rt].w; return; }
		Erase(tr[rt].ch[x & 1], x >> 1, dep + 1);
		Pushup(rt);
	}
	void Modify(int rt) {
		if (rc(rt)) Modify(rc(rt));
		swap(lc(rt), rc(rt));
		Pushup(rt);   
	}
}
using namespace Trie;
int n, q, a[N], adt, pdt[N];
int main() {
	n = rd(), q = rd();
	F(i, 1, n) a[i] = rd(), Insert(root, a[i], 1);
	F(i, 1, q) {
		int op = rd(), x, y;
		if (op == 0) {
			x = rd(), y = rd();
			Insert(root, y, 1), Erase(root, a[x] + adt - pdt[x], 1);
			pdt[x] = adt, a[x] = y;
		} 
		else if (op == 1) ++adt, Modify(root);
		else cout << tr[1].val << '\n';
	}
	return 0;
}
```
