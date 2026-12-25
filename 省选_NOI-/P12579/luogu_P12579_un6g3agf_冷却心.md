确定数组 $b$ 等价于确定其前缀和 $B$ 数组。每次询问 $B$ 中两个数之差，并且已知 $B_0=0$。把询问两数之差转化为在两个位置之间连边，那么确定 $B$ 数组等价于通过连边使得这 $n+1$ 个位置连通。于是问题转化为：给定一张完全图，边 $(u,v)$ 的权值为 $\gcd(a_{u+1},\dots,a_v)$，$u<v$，求出这张图的最小生成树。需要支持对 $a_i$ 单点修改。

先不考虑带修。我们对最小生成树有观察：每条边的一端都是 $0$ 或 $n$。证明是简单的，能发现边 $(0,n)$ 一定在 mst 上，因为他是权值最小的边，考察生成树上一条边 $(u,v)$，满足 $u<v$ 且 $u\ne 0$ 且 $v \ne n$，此时 $u,v$ 存在一端不经过 $(u,v)$ 能与 $0$ 或 $n$ 连通，不妨以 $u$ 和 $0$ 连通为例，此时直接把 $(u,v)$ 改为 $(0,v)$，发现连通性并无改变，且边权不劣。所以每个点只有往 $0$ 连和往 $n$ 连两种情况，取最小值得到答案。

所以问题变成：给定数列 $a_1,\dots,a_n$，支持单点修改，求出 $\gcd(\{a_n\})+\sum \min\{\gcd(a_1,\dots,a_i),\gcd(a_{i+1},\dots,a_n)\}$。注意到前缀 $\gcd$ 不增，后缀 $\gcd$ 不减，所以一定是一段前缀把 $\min$ 取在后者，一段后缀把 $\min$ 取在前者。于是我们用一颗线段树维护区间 $\gcd$，二分求出分界点，那么变成求出一端前缀的全局后缀 $\gcd$ 之和和一段后缀的全局前缀 $\gcd$ 之和，我们求出前后缀 $\gcd$ 总和之后可以转化为求出一段前缀的前缀 $\gcd$ 之和和一段后缀的后缀 $\gcd$ 之和。同样用线段树维护，经典结论是一个序列的前缀 $\gcd$ 种类数是 $O(\log V)$ 的，所以我们对线段树上每个区间维护这 $O(\log V)$ 个前后缀 $\gcd$ 变化点，合并区间直接暴力合并即可，然后做完了。下面是复杂度分析。

引理：使用辗转相除法求出 $n$ 个值域为 $V$ 的正整数的 $\gcd$ 的复杂度是 $O(n+\log V)$ 的。证明考察求 $\gcd$ 的过程，我们维护了一个临时变量 $g$ 表示当前求出的 $\gcd$，依次和这 $n$ 个数求 $\gcd$ 得到答案。其中的辗转相除法，我们每次把 $g$ 和当前数求 $\gcd$，除了第一次递归以外，$g$ 单调不增，和普通两个数求最大公约数相同，总递归次数是 $O(\log V)$ 的，所以均摊下来总复杂度是 $O(n+\log V)$。

根据引理，线段树维护单点修改，区间查 $\gcd$ 的复杂度可以做到 $O(\log n+\log V)$，因为等价于对 $O(\log n)$ 个区间的 $\gcd$ 求最大公约数，但是写法要魔改，我们需要维护一个全局变量 $g$，只拿这 $O(\log n)$ 个区间的答案和他求最大公约数，而非在递归过程中求当前子区间的答案，这样和引理内分析的过程相同，复杂度正确。对于前面的二分过程，复杂度 $O(\log n(\log n+\log V))$，对于后面的线段树维护前后缀的前后缀 $\gcd$ 之和，合并左右区间的复杂度分析也类似，可以做到单次合并 $O(\log V)$，所以总复杂度 $O(\log n\log V)$，总复杂度依然是 $O(q\log n(\log n+\log V))$。

由于合并常数很大所以依然有点卡常。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 1e5 + 10;
int n, Q, A[N];

int gcd(int x, int y) {
	if (x > y) swap(x, y);
	while (x) swap(x, y), x %= y;
	return y;
}

#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
namespace DS1 {

int tr[N << 2];
void build(const int p, const int l, const int r) {
	if (l == r) { tr[p] = A[l]; return ; }
	int mid = (l + r) >> 1; build(ls(p), l, mid), build(rs(p), mid + 1, r);
	tr[p] = gcd(tr[ls(p)], tr[rs(p)]); return ;
}
void update(const int p, const int l, const int r, const int x) {
	if (l == r) { tr[p] = A[l]; return ; }
	int mid = (l + r) >> 1;
	if (x <= mid) update(ls(p), l, mid, x);
	else update(rs(p), mid + 1, r, x);
	tr[p] = gcd(tr[ls(p)], tr[rs(p)]); return ;
}
int res;
void query(const int p, const int l, const int r, const int x, const int y) {
	if (x <= l && y >= r) { res = gcd(res, tr[p]); return ; }
	int mid = (l + r) >> 1;
	if (x <= mid) query(ls(p), l, mid, x, y);
	if (y > mid) query(rs(p), mid + 1, r, x, y);
}
const int query(int x, int y) {
	res = 0; query(1, 1, n, x, y); return res;
}
}

namespace DS2 {

struct Node {
	int g, l, r; LL psum, ssum; vector<pair<int, int> > pre, suf;
} tr[N << 2];
const Node operator+(const Node a, const Node b) {
	Node res = {0, a.l, b.r, 0, 0, a.pre, b.suf};
	int cur = a.g;
	for (auto [x, k] : b.pre) {
		cur = gcd(cur, k); if (cur != res.pre.rbegin()->second) res.pre.push_back({x, cur});
	}
	res.g = cur; cur = b.g;
	for (auto [x, k] : a.suf) {
		cur = gcd(cur, k); if (cur != res.suf.rbegin()->second) res.suf.push_back({x, cur});
	}
	for (int i = (int)res.pre.size() - 1, p = res.r + 1; i >= 0; p = res.pre[i --].first)
		res.psum += 1ll * res.pre[i].second * (p - res.pre[i].first);
	for (int i = (int)res.suf.size() - 1, p = res.l - 1; i >= 0; p = res.suf[i --].first)
		res.ssum += 1ll * res.suf[i].second * (res.suf[i].first - p);
	return res;
}
void build(const int p, const int l, const int r) {
	if (l == r) { tr[p] = {A[l], l, l, A[l], A[l], {{l, A[l]}}, {{l, A[l]}}}; return ; }
	int mid = (l + r) >> 1; build(ls(p), l, mid), build(rs(p), mid + 1, r);
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
void update(const int p, const int l, const int r, const int x) {
	if (l == r) { tr[p] = {A[l], l, l, A[l], A[l], {{l, A[l]}}, {{l, A[l]}}}; return ; }
	int mid = (l + r) >> 1;
	if (x <= mid) update(ls(p), l, mid, x);
	else update(rs(p), mid + 1, r, x);
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
Node query(const int p, const int l, const int r, const int x, const int y) {
	if (x <= l && y >= r) return tr[p];
	int mid = (l + r) >> 1;
	if (x > mid) return query(rs(p), mid + 1, r, x, y);
	if (y <= mid) return query(ls(p), l, mid, x, y);
	return query(ls(p), l, mid, x, y) + query(rs(p), mid + 1, r, x, y);
}

}

LL Solve() {
	int l = 0, r = n;
	while (l + 1 < r) {
		int mid = (l + r) >> 1;
		if (DS1::query(1, mid) >= DS1::query(mid + 1, n)) l = mid;
		else r = mid;
	}
	int p = (DS1::query(1, r) >= DS1::query(r + 1, n) ? r : l);
	LL Ans = 0; 
	if (p) Ans += DS2::query(1, 1, n, 1, p).psum;	
	if (p < n - 1) Ans += DS2::query(1, 1, n, p + 2, n).ssum;
	return DS2::tr[1].psum + DS2::tr[1].ssum - Ans - (p < n ? DS1::tr[1] : 0);
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> Q;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	DS1::build(1, 1, n); DS2::build(1, 1, n);
	cout << Solve() << "\n"; int x, y;
	while (Q --) {
		cin >> x >> y; A[x] = y; 
		DS1::update(1, 1, n, x), DS2::update(1, 1, n, x);
		cout << Solve() << "\n";
	}
	return 0;
}
```
