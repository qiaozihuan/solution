容易想到朴素的 $O(n^2)$ dp，记 $g_i$ 表示处理完前 $i$ 天，且在第 $i$ 天烹饪并清空冰箱的答案，转移枚举上一次烹饪并清空在 $j-1$ 天，需要保证后一天 $j$ 买的菜到 $i$ 的新鲜度 $F_j+j-i\ge l_i$，移项得到下面的转移式：

$$g_i=\max_{1\le j\le i,F_j+j\ge l_i+i} g_{j-1}+C_i(F_j+j-i).$$

把 $-iC_i$ 项提出来之后容易发现 $j$ 对 $i$ 的贡献是一个一次函数，考虑用李超树维护，但是他需要满足 $F_j+j\ge l_i+i$，所以使用线段树套李超树，每次在 $F_j+j$ 单点及其所有线段树上祖先插入，$[l_i+i,+\infin]$ 区间查询最大点值即可，复杂度 2log。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 3e5 + 10;
int n, A[N], C[N], L[N]; LL F[N];

namespace Sarasa {
	struct Seg { LL k, b; } seg[N]; int stot;
	LL calc(int u, int x) { return (!u ? -1e18 : seg[u].k * x + seg[u].b); }
	int ls[N * 30], rs[N * 30], tr[N * 30], ptot;
	void update(int& p, int l, int r, int u) {
		if (!p) p = ++ ptot;
		int mid = (l + r) >> 1;
		if (calc(tr[p], mid) < calc(u, mid)) swap(u, tr[p]);
		if (calc(tr[p], l) < calc(u, l)) update(ls[p], l, mid, u);
		if (calc(tr[p], r) < calc(u, r)) update(rs[p], mid + 1, r, u);
	}
	LL query(int p, int l, int r, int x) {
		if (!p) return -1e18;
		int mid = (l + r) >> 1;
		return max(calc(tr[p], x), (x <= mid ? query(ls[p], l, mid, x) : query(rs[p], mid + 1, r, x)));
	}

	#define ls(x) (x << 1)
	#define rs(x) (x << 1 | 1)
	int rt[N << 2], lim = 3e5;
	void update(int p, int l, int r, int x, int u) {
		update(rt[p], 1, lim, u); if (l == r) return ;
		int mid = (l + r) >> 1;
		(x <= mid ? update(ls(p), l, mid, x, u): update(rs(p), mid + 1, r, x, u));
	}
	LL query(int p, int l, int r, int x, int y, int u) {
		if (x > r || y < l) return -1e18;
		if (x <= l && y >= r) return query(rt[p], 1, lim, u);
		int mid = (l + r) >> 1;
		return max(query(ls(p), l, mid, x, y, u), query(rs(p), mid + 1, r, x, y, u));
	}
	void insseg(LL k, LL b, int l) { seg[++ stot] = {k, b}; update(1, 1, lim, l, stot); }
	LL query(int l, int x) { return query(1, 1, lim, l, lim, x); }
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	for (int i = 1; i <= n; i ++) cin >> C[i];
	for (int i = 1; i <= n; i ++) cin >> L[i];
	F[0] = 0;
	for (int i = 1; i <= n; i ++) {
		Sarasa::insseg(A[i] + i, F[i - 1], A[i] + i);
		F[i] = Sarasa::query(L[i] + i, C[i]) - 1ll * i * C[i];
	}
	if (F[n] >= 0) cout << F[n] << "\n";
	else cout << "Impossible\n";
	return 0;
}
```
