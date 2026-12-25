## solution

这道题的矩阵数颜色不太适合使用莫队或者扫描线，于是考虑用 `bitset` 维护这个集合。

外层猫树分治，将所有询问放在当前的区间内使得当前区间包含所有询问的行区间，若询问 $(l,r,a,b)$ 跨过当前区间 $[L,R]$ 的中点，则通过将 $(l,mid,a,b)$ 和 $(mid+1,r,a,b)$ 的答案并起来即可，否则下放到左右区间求解。

具体的，从 $mid$ 向 $L$ 扫描，维护所有列的元素并集，这个用线段树可以 $O(\frac{n^2}\omega)$ 的合并，扫描到一个询问的左端点，则把询问的列区间并至这个询问的答案中。右侧区间同理用扫描线维护。

最后就是一些卡常小技巧：

1. 快读快写。
2. 只使用一个线段树。
3. 优化线段树左右子结点的计算方式，使得线段树只用二倍空间，具体实现看代码。
4. 线段树 `query` 的时候直接把答案并至传参中。
5. 线段树每次并上一个行的时候，把当前行当作数组传参如函数中，叶子节点调用传参的数组。

## code

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
using namespace std;
const int maxn = 2005, maxq = 5e5 + 5;
int n, a[maxn][maxn], q;
#define gc getchar
#define pc putchar
inline int read(int x = 0, int ch = gc()) {
	while (!isdigit(ch)) ch = gc();
	while (isdigit(ch)) 
		x = x * 10 + ch - '0', ch = gc();
	return x;
}
char out[100];
inline int write(int x, int tot = 0) {
	if (x == 0) pc('0');
	while (x) out[++tot] = x % 10 + '0', x /= 10;
	for (int i = tot; i >= 1; i--) pc(out[i]);
	return pc('\n');
}
struct qry { 
	int a, b, c, d, id; 
	inline void input(int i) { a = read(), b = read(), c = read(), d = read(), id = i; }
};
vector <qry> Le[maxn], Ri[maxn];
using bit = bitset <maxn>;
bit t[maxn << 1], ans[maxq];
#define mid (l + r >> 1)
#define ls (mid << 1)
#define rs (ls | 1)
void clear(int l, int r, int i) {
	t[i].reset();
	if (l == r) return;
	clear(l, mid, ls),
	clear(mid + 1, r, rs);
	return;
}
void query(int l, int r, int i, int a, int b, bit &temp) {
	if (a <= l && r <= b) return temp |= t[i], void();
	if (a <= mid) query(l, mid, ls, a, b, temp);
	if (mid < b) query(mid + 1, r, rs, a, b, temp);
	return;
}
void merge(int l, int r, int i, int *arr) {
	if (l == r) return t[i][arr[l]] = 1, void();
	merge(l, mid, ls, arr), merge(mid + 1, r, rs, arr);
	return t[i] = t[ls] | t[rs], void();
}
void solve(int l, int r, vector <qry> &Q) {
	if (Q.empty()) return;
	if (l == r) {
		clear(1, n, 1), merge(1, n, 1, a[l]);
		for (const qry &qr : Q) 
			query(1, n, 1, qr.c, qr.d, ans[qr.id]);
		return;
	}
	vector <qry> L, R;
	for (const qry &qr : Q) 
		if (qr.b <= mid) L.push_back(qr);
		else if (qr.a > mid) R.push_back(qr);
		else Le[qr.a].push_back(qr), 
			 Ri[qr.b].push_back(qr);
	clear(1, n, 1);
	for (int i = mid; i >= l; i--) {
		merge(1, n, 1, a[i]);
		for (const qry &qr : Le[i])
			query(1, n, 1, qr.c, qr.d, ans[qr.id]);
	}
	clear(1, n, 1);
	for (int i = mid + 1; i <= r; i++) {
		merge(1, n, 1, a[i]);
		for (const qry &qr : Ri[i])
			query(1, n, 1, qr.c, qr.d, ans[qr.id]);
	}
	for (int i = l; i <= r; i++) 
		Le[i].clear(), Ri[i].clear();
	return Q.clear(), solve(l, mid, L), solve(mid + 1, r, R);
}
signed main() {
	ios::sync_with_stdio(0);
	n = read();
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			a[i][j] = read();
	q = read();
	vector <qry> Q(q);
	for (int i = 0; i < q; i++) Q[i].input(i);
	solve(1, n, Q);
	for (int i = 0; i < q; i++) write(ans[i].count());
	return 0;
}
```
