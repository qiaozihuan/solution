这是一个跑不过双 $\log$ 的单 $\log$ 做法。

考虑双 $\log$ 做法是怎么做的。令 $a_i(1\le i\le n)$ 为给定的 $x$ 坐标递增的点序列，开一棵线段树维护区间上凸壳，第 $i$ 次查询相当于在 $[i+2,n]$ 区间组成的点的上凸壳中，找到一个在经过 $a_i,a_{i+1}$ 两点的直线上的点 $a_j$，那么线段 $a_{j-1},a_j$ 就是答案。

这个过程显然可以 $O(n\log n)$ 预处理之后，线段树上二分实现。复杂度 $O(n\log^2 n)$，因为每次查询都要二分斜率所以是双 $\log$ 的。

有一个避免二分的做法。考虑对 $i=1,2,\cdots, n-2$ 的询问直线 $a_i,a_{i+1}$ 离线下来并按照斜率从大到小排序。那么每次在线段树节点中查询的斜率是单调递增的，于是记录一个 $p_x$ 表示当前斜率下查询 $x$ 的切点位置即可。

由于线段树节点凸壳点数是 $O(n\log n)$ 的，所以 $p_x$ 的总移动次数是 $O(n\log n)$ 的，所以复杂度是 $O(n\log n)$ 的。但是实测跑得没有二分快，可能是因为 $p_x$ 的移动次数卡得比较满。

```cpp
// Problem: P4758 [CERC2014] Mountainous landscape
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P4758
// Memory Limit: 125 MB
// Time Limit: 5000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
#define ll long long
using namespace std;

namespace vbzIO {
    char ibuf[(1 << 20) + 1], *iS, *iT;
    // #if ONLINE_JUDGE
    // #define gh() (iS == iT ? iT = (iS = ibuf) + fread(ibuf, 1, (1 << 20) + 1, stdin), (iS == iT ? EOF : *iS++) : *iS++)
    // #else
    #define gh() getchar()
    // #endif
    #define mt make_tuple
    #define mp make_pair
    #define fi first
    #define se second
    #define pc putchar
    #define pb emplace_back
    #define ins insert
    #define era erase
    typedef tuple<int, int, int> tu3;
    typedef pair<int, int> pi;
    inline int rd() {
        char ch = gh();
        int x = 0;
        bool t = 0;
        while (ch < '0' || ch > '9') t |= ch == '-', ch = gh();
        while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gh();
        return t ? ~(x - 1) : x;
    }
    inline void wr(int x) {
        if (x < 0) x = ~(x - 1), putchar('-');
        if (x > 9) wr(x / 10);
        putchar(x % 10 + '0');
    }
}
using namespace vbzIO;

const int N = 1e5 + 100;

int n, pos[N << 2], id[N], ans[N];
vector<int> tr[N << 2];

struct node {
	int x, y;
	node () { }
	node (int _x, int _y) : x(_x), y(_y) { }
	node operator - (const node &rhs) const { return node(x - rhs.x, y - rhs.y); }
	ll operator * (const node &rhs) const { return 1ll * x * rhs.y - 1ll * y * rhs.x; }
} a[N];

#define ls x << 1
#define rs x << 1 | 1
#define mid ((l + r) >> 1)

void init(int l, int r, int x) {
	for (int i = l; i <= r; i++) {
		int sz = tr[x].size();
		while (sz > 1 && (a[i] - a[tr[x][sz - 1]]) * (a[tr[x][sz - 1]] - a[tr[x][sz - 2]]) < 0) tr[x].pop_back(), sz--;
		tr[x].pb(i);
	}
}

bool calc(int k, int x) {
	while (pos[x] < tr[x].size() - 1 && (a[k + 1] - a[k]) * (a[tr[x][pos[x]]] - a[k]) < (a[k + 1] - a[k]) * (a[tr[x][pos[x] + 1]] - a[k])) pos[x]++;
	return (a[k + 1] - a[k]) * (a[tr[x][pos[x]]] - a[k]) > 0;
}

void build(int l, int r, int x) {
	tr[x].clear(), init(l, r, x), pos[x] = 0;
	if (l == r) return;
	build(l, mid, ls), build(mid + 1, r, rs);
}

int qry(int l, int r, int p, int k, int x) {
	if (p <= l) {
		if (!calc(k, x)) return 0;
		if (l == r) return l;
	}
	if (p <= mid) {
		int res = qry(l, mid, p, k, ls);
		if (res) return res;
	}
	return qry(mid + 1, r, p, k, rs);
}

void solve() {
	n = rd();  
	for (int i = 1, x, y; i <= n; i++) 
		x = rd(), y = rd(), a[i] = node(x, y);
	build(1, n, 1);
	for (int i = 1; i <= n - 2; i++) id[i] = i;
	sort(id + 1, id + n - 1, [] (int &x, int &y) { return (a[x + 1] - a[x]) * (a[y + 1] - a[y]) < 0; });
	for (int i = 1; i <= n - 2; i++) {
		int p = qry(1, n, id[i] + 2, id[i], 1);
		ans[id[i]] = (!p) ? 0 : (p - 1);
	}
	for (int i = 1; i <= n - 2; i++)
		wr(ans[i]), pc(' ');
	wr(0), pc('\n');
}

signed main() {
	int T = rd();
	while (T--) solve();
    return 0;
}
```
