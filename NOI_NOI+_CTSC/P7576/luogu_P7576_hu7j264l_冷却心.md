shiroha 可爱捏。

给一个巨大暴力线段树做法，但是数据没卡？

先考察一个序列 $a$ 变换到另一个序列 $b$ 的最小操作次数。我们记增量 $d_i=b_i-a_i$，且 $d_0=0$，显然 $d_i$ 必非负，那么操作次数显然最少为 $\sum \max(d_i-d_{i-1},0)$。证明是 naive 的，考虑统计什么时候会新开一段加一即可。

本题需要多次询问，所以直接想线段树。考虑如何合并左右区间信息。我们对树上每个区间维护 $f_{a,b,p}$ 表示这个区间的左端点的增量为 $a$，右端点的增量为 $b$，区间内的最小操作次数是 $p$，的序列价值总和。记左区间维护的信息是 $f$，右区间是 $g$，当前合并的父区间为 $h$，那么：

$$f_{a,b,p} \times g_{c,d,q} \rightarrow h_{a,d,p+q-c+\max(0,c-b)}.$$

然后做完了。$n,q$ 同阶，时间复杂度 $O(nt^6\log n)$，可能会被卡常，可以通过调整上述六维的枚举顺序轻松通过。

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define LL long long
#define uint unsigned int
using namespace std;
const int N = 1e5 + 10;
const int MOD = 10007;
int n, Q, T, A[N];

struct Node { uint F[4][4][4]; } tr[N << 2];
const Node operator+(const Node& l, const Node& r) {
	if (l.F[0][0][0] == 114514) return r;
	if (r.F[0][0][0] == 114514) return l;
	Node res; memset(res.F, 0, sizeof res.F);
	for (int p = 0; p <= T; p ++) for (int q = 0; q <= T; q ++)
		for (int c = 0; c <= q; c ++) for (int b = 0; b <= p; b ++)
			if (p + q - c + max(0, c - b) <= T) 
				for (int a = 0; a <= p; a ++) for (int d = 0; d <= q; d ++)
					(res.F[a][d][p + q - c + max(0, c - b)] += (l.F[a][b][p] * r.F[c][d][q])) %= MOD;
	return res;
}
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
void build(int p, int l, int r) {
	if (l == r) {
		for (int i = 0; i <= T; i ++) tr[p].F[i][i][i] = (A[l] + i) % MOD;
		return ;
	}
	int mid = (l + r) >> 1; build(ls(p), l, mid); build(rs(p), mid + 1, r);
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
Node query(int p, int l, int r, int x, int y) {
	if (x > r || y < l) { Node res; res.F[0][0][0] = 114514; return res; }
	if (x <= l && y >= r) return tr[p];
	int mid = (l + r) >> 1;
	return query(ls(p), l, mid, x, y) + query(rs(p), mid + 1, r, x, y);
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> Q >> T;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	build(1, 1, n); int x, y;
	while (Q --) {
		cin >> x >> y;
		Node res = query(1, 1, n, x, y); uint Ans = 0;
		for (int i = 0; i <= T; i ++) for (int j = 0; j <= T; j ++) for (int k = 0; k <= T; k ++)
			Ans += res.F[i][j][k];
		cout << Ans % MOD << "\n";
	}
	return 0;
}
```
