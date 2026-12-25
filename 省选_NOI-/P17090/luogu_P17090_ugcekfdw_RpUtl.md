奶龙题，读完题就秒了，没啥意思（不过可能是我写假了，纯数据水）。

首先考虑去掉队头的限制，找到区间 $[l,r]$ 的所有严格前缀最大值，记为 $p_{1\sim k}$，只需要考虑将 $\forall 1\le i<k$，将 $(p_{i},p_{i+1})$ 中的所有数插入队尾即可。

显然，一个区间的插入队尾的操作，我们只关心第一个操作和最后一个操作（用来合并两个区间）以及执行整个操作序列后队列会有多少个数，可以拿结构体封装一下。

然后倍增处理一下即可，复杂度不难做到 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 10;
int n, q, a[N];
struct val {
	int st, ed, sum, ok;
	val(){}
	val(int x): st(x), ed(x), sum(1), ok(1){}
	val(int st, int ed, int sum, int ok): st(st), ed(ed), sum(sum), ok(ok){}
} res[20][N];
val operator + (const val &u, const val &v) {
	if (!u.ok) return v;
	if (!v.ok) return u;
	return val(u.st, v.ed, u.sum + v.sum - (u.ed < v.st), 1);
}
struct sgt{
	val w[N << 2], tmp;
	#define ls (p << 1)
	#define rs (p << 1 | 1)
	void pushup(int p) {
		w[p] = w[ls] + w[rs];
	}
	void build(int p, int l, int r) {
		if (l == r) w[p] = val(a[l]);
		else {
			int mid = (l + r) >> 1;
			build(ls, l, mid);
			build(rs, mid + 1, r);
			pushup(p);
		}
	}
	void ask(int p, int l, int r, int L, int R) {
		if (L > R) return;
		if (L <= l && r <= R) {
			tmp = tmp + w[p];
		} else {
			int mid = (l + r) >> 1;
			if (L <= mid) ask(ls, l, mid, L, R);
			if (R > mid) ask(rs, mid + 1, r, L, R);
		}
	}
} tr;
int stk[N], top, nxt[20][N];
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i];
	tr.build(1, 1, n);
	for (int i = 1; i <= n; i++) {
		while(top && a[stk[top]] < a[i]) nxt[0][stk[top--]] = i;
		stk[++top] = i;
	}
	while (top) nxt[0][stk[top--]] = n + 1;
	for (int i = 1; i <= n; i++) {
		if (i + 1 < nxt[0][i]) {
			tr.tmp = val(0, 0, 0, 0);
			tr.ask(1, 1, n, i + 1, nxt[0][i] - 1);
			res[0][i] = tr.tmp;
		} else res[0][i] = val(0, 0, 0, 0);
	}
	nxt[0][n + 1] = n + 1;
	for (int i = 1; i <= 19; i++) {
		for (int j = 1; j <= n + 1; j++) {
			nxt[i][j] = nxt[i - 1][nxt[i - 1][j]];
			res[i][j] = res[i - 1][j] + res[i - 1][nxt[i - 1][j]];
		}
	}
	int l, r;
	val ans;
	while (q--) {
		ans = val(0, 0, 0, 0);
		cin >> l >> r;
		for (int i = 19; i >= 0; i--) {
			if (nxt[i][l] <= r) {
				ans = ans + res[i][l];
				l = nxt[i][l];
			}
		}
		if (l + 1 <= r) {
			tr.tmp = val(0, 0, 0, 0);
			tr.ask(1, 1, n, l + 1, r);
			ans = ans + tr.tmp;
		}
		cout << ans.sum + 1 << '\n';
	}
	return 0;
}
```
