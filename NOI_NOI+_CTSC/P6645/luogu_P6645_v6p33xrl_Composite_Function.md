赛时被卡常了，结果 lg 一交直接过。我呃呃。

---

注意到 $[l,r)$ 不太好，让 $r \leftarrow r-1$ 把区间换成 $[l,r]$。

记优先级最高的问询答案是 $ans_1$，另一个是 $ans_2$。

注意到他让我们算的是区间交集的最小。也就是 $[\max{l},\min{r}]$（如果左边大于右边就视作空集）。首先优先考虑的是 $ans_1$ 怎么算。建立 `multiset` 用于计算 $\max{l}$ 和 $\min{r}$。下面分两类：

- $\max{l} \le \min{r}$。那么最终 $ans_1$ 所对应区间 $[l,r]$ 是固定的。只需要考虑以 $l$ 为左端点的区间右端点最小和以 $r$ 为右端点的区间左端点最大。这个东西 `multiset` 可以解决
- 接下来考虑 $\max{l} > \min{r}$。那么只需要找两个区间 $[l_1,r_1]$ 和 $[l_2,r_2]$ 满足 $r_1<l_2$。那么 $ans_2$ 就是 $r_2-l_1+1$ 的最小值。

第二类比较难。这里有一个 trick。开一个线段树，类似猫树的思想，可以找到一个线段树节点 $[l,r]$ 对应两个子节点 $[l,mid]$ 和 $[mid+1,r]$，满足 $l \le r_1 \le mid < mid+1 \le l_1 \le r$。我们把 $l$、$r$ 的信息插到树里去，那么每次问询就是所有右端点在 $[l,mid]$ 的最大左端点和左端点在 $[mid+1,r]$ 的最小右端点连起来得到的区间。

注意到每次修改只有 $O(\log n)$ 个节点被修改。只用在叶节点处开 `multiset` 即可。最终复杂度 $O(n\log n + q\log n)$。

我的实现常数巨大且模拟赛题的时限 2s，光荣被卡。~~这时候就不得不提到 noip t4 了。~~/ll

---

```cpp
const int N = 5e5 + 10, M = 1e6 + 10, inf = 0x3f3f3f;
//int st;
int q;
multiset<int> st1, st2, stl[M], str[M];
multiset<int> trl[M << 1], trr[M << 1];
int mn[M << 1], ls[M << 1], rs[M << 1], mnr[M << 1], mxl[M << 1], cnt, rt;

void build(int &u, int l, int r) {
	u = ++cnt;
	mn[u] = mnr[u] = inf;
	mxl[u] = -inf;
	if (l == r) return;
	int mid = (l + r) >> 1;
	build(ls[u], l, mid);
	build(rs[u], mid + 1, r);
}

void addl(int u, int l, int r, int qx, int x) {
	if (l == r) {
		trl[u].insert(x);
		mxl[u] = *trl[u].rbegin();
		return;
	}
	int mid = (l + r) >> 1;
	if (qx <= mid) addl(ls[u], l, mid, qx, x);
	else addl(rs[u], mid + 1, r, qx, x);
	mn[u] = min(mn[ls[u]], mn[rs[u]]);
	mxl[u] = max(mxl[ls[u]], mxl[rs[u]]);
	mn[u] = min(mn[u], mnr[rs[u]] - mxl[ls[u]] + 1);
}
void addr(int u, int l, int r, int qx, int x) {
	if (l == r) {
		trr[u].insert(x);
		mnr[u] = *trr[u].begin();
		return;
	}
	int mid = (l + r) >> 1;
	if (qx <= mid) addr(ls[u], l, mid, qx, x);
	else addr(rs[u], mid + 1, r, qx, x);
	mn[u] = min(mn[ls[u]], mn[rs[u]]);
	mnr[u] = min(mnr[ls[u]], mnr[rs[u]]);
	mn[u] = min(mn[u], mnr[rs[u]] - mxl[ls[u]] + 1);
}
void dell(int u, int l, int r, int qx, int x) {
	if (l == r) {
		trl[u].erase(trl[u].find(x));
		mxl[u] = trl[u].empty()? -inf : *trl[u].begin();
		return;
	}
	int mid = (l + r) >> 1;
	if (qx <= mid) dell(ls[u], l, mid, qx, x);
	else dell(rs[u], mid + 1, r, qx, x);
	mn[u] = min(mn[ls[u]], mn[rs[u]]);
	mxl[u] = max(mxl[ls[u]], mxl[rs[u]]);
	mn[u] = min(mn[u], mnr[rs[u]] - mxl[ls[u]] + 1);
}
void delr(int u, int l, int r, int qx, int x) {
	if (l == r) {
		trr[u].erase(trr[u].find(x));
		mnr[u] = trr[u].empty()? inf : *trr[u].rbegin();
		return;
	}
	int mid = (l + r) >> 1;
	if (qx <= mid) delr(ls[u], l, mid, qx, x);
	else delr(rs[u], mid + 1, r, qx, x);
	mn[u] = min(mn[ls[u]], mn[rs[u]]);
	mnr[u] = min(mnr[ls[u]], mnr[rs[u]]);
	mn[u] = min(mn[u], mnr[rs[u]] - mxl[ls[u]] + 1);
}

signed main() {
	rin >> q;
	build(rt, 1, 1e6);
	char op;
	for (int i = 1, l, r; i <= q; ++i) {
		cin >> op, rin >> l >> r, --r;
		if (op == 'A') {
			st1.insert(r), st2.insert(l);
			stl[r].insert(l), str[l].insert(r);
			addl(1, 1, 1e6, r, l), addr(1, 1, 1e6, l, r);
		} else {
			st1.erase(st1.find(r)), st2.erase(st2.find(l));
			stl[r].erase(stl[r].find(l)), str[l].erase(str[l].find(r));
			dell(1, 1, 1e6, r, l), delr(1, 1, 1e6, l, r);
		}
		int L = *st2.rbegin(), R = *st1.begin();
		if (L <= R) cout << (*str[L].begin()) - (*stl[R].rbegin()) + 1 << endl;
		else cout << mn[rt] << endl;
	}
//	int ed;
//	cerr << (&ed - &st) / 1024 / 1024 << endl;
	return 0;
}
```
