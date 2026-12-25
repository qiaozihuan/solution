# P5797 [SEERC 2019] Max or Min 题解

对每个询问可以拆开来，假设当前在询问 $k$，将所有小于 $k$ 的记作$ -1$，等于 $k$ 的记作 $0$，大于 $k$ 的记作 $1$，发现答案为 $f = cnt(-1) + cnt(1) + \sum \lfloor \frac{len_i}{2} \rfloor$，其中 $len_i$ 表示一段极长的 $\pm 1$ 交替的序列长度。

证明：

1. $f = 0$ 当且仅当所有值全部为 $k$。
2. 每一次操作至多使 $f$ 减少 $1$，这说明 $f$ 是答案的下界。
3. $f = cnt(-1) + cnt(1) + \sum \lfloor \frac{len_i}{2} \rfloor$ 一定是能取到的。因为对于所有不等于 $0$ 的位置肯定需要花费 $1$ 代价，对于一个长度为 $len$ 的 $\pm 1$ 交替序列，$\pm 1$ 中必有一个元素的出现个数为 $ \lfloor \frac{len_i}{2} \rfloor$，若是 $1$，则对每个 $1$ 进行 $\min$  操作，否则对每个 $-1$ 进行 $\max$ 操作，就可以将 $\pm 1$ 交替序列变成全为 $1$ 的序列或全为 $-1$ 的序列，之后只要不断找到 $a_i = 0$ 且 $a_{i - 1} \not = 0$ 的位置，对 $a_{i - 1}$ 操作即可，总代价恰好为 $f$。

用线段树维护每个区间的 $\sum \lfloor \frac{len_i}{2} \rfloor$，这需要额外维护左右端点元素以及区间内从左端点开始的 $\pm 1$ 交替序列长度和以右端点结尾的 $\pm 1$ 交替序列长度。由于每个点至多进行两次单点修改（从 $1$ 到 $0$ 和从 $0$ 到 $-1$），所以总复杂度为 $O(n\log n)$。

代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
typedef unordered_map < int, int > umpii;
typedef unordered_map < ll, ll > umpll;
typedef pair < int, int > pii;
typedef pair < ll, ll > pll;
typedef priority_queue < int, vector< int >, greater< int > > pqi;
typedef priority_queue < ll, vector< ll >, greater< ll > > pql;
#define mpr make_pair
#define FT first
#define SD second
#define isd isdigit
#define pb push_back
#define gcd __gcd
#define vc vector
#define lowbit(p) (p & (-p))
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
const int inf = 0x3f3f3f3f;
const double eps = 1e-6;
const int N = 2e5 + 5;
int n, m;
int a[N], b[N], cnt[N];
ll ans, sum;
struct nde{
	int sum, l, r, lb, re, len;
};
nde mrg(nde A, nde B) {
	nde res;
	res.lb = A.lb ,res.re = B.re;
    res.len = A.len + B.len;
	if (A.re == -B.lb && A.re != 0) 
		res.sum = A.sum - A.r / 2 + B.sum - B.l / 2 + (A.r + B.l) / 2;
	else 
		res.sum = A.sum + B.sum;
	if (A.l == A.len && A.re == -B.lb && A.re != 0)
        res.l = A.l + B.l;
    else
        res.l = A.l;
    if (B.l == B.len && A.re == -B.lb && A.re != 0)
        res.r = A.r + B.l;
    else
        res.r = B.r;
	return res;
}
struct segtree{
	nde tr[4 * N];
	void upd(int p, int l, int r, int k, int x) {
		if (l == r) {
            tr[p].len = 1;
			tr[p].sum = 0, tr[p].l = tr[p].r = (x != 0 );
			tr[p].lb = tr[p].re = x;
			return;
		}
		int mid =(l + r) >> 1;
		if (k <= mid)
			upd(ls(p), l, mid, k, x);
		else
			upd(rs(p), mid + 1, r, k, x);
		tr[p] = mrg(tr[ls(p)], tr[rs(p)]);
	} 
	void bld(int p, int l, int r) {
		if (l == r) {
            tr[p].len = 1;
			tr[p].sum = 0, tr[p].l = tr[p].r = 1;
			tr[p].lb = tr[p].re = 1;
			return;
		}
		int mid = (l + r) >> 1;
		bld(ls(p), l, mid);
		bld(rs(p), mid + 1, r);
		tr[p] = mrg(tr[ls(p)], tr[rs(p)]);
	}
} t;
vc < int > p[N];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		cnt[a[i]]++;
		p[a[i]].pb(i);
	}
	t.bld(1, 1, n);
	for (int i = 1, pos, lst; i <= m; i++) {
		ans = 0;
		for (auto j : p[i - 1])
			t.upd(1, 1, n, j, -1);
		for (auto j : p[i])
			t.upd(1, 1, n, j, 0);
		ans = t.tr[1].sum + n - cnt[i]; 
        if (t.tr[1].lb == -t.tr[1].re && t.tr[1].lb != 0) {
            ans -= t.tr[1].l / 2 + t.tr[1].r / 2;
            ans += (t.tr[1].l + t.tr[1].r) / 2;
        }
		if (cnt[i] == 0) {
			cout << -1 << ' ';
            continue;
		}
		cout << ans << ' ';
	}
    return 0;
}
```
