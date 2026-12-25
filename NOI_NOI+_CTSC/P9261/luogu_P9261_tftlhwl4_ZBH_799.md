## 前置知识

平面图欧拉公式：$V-E+F=c$
其中，$V$ 是顶点数，$E$ 是边数，$F$ 是把平面图边不相交地画在平面上后分出来的图形数量（不包括最外侧的无限大平面），$c$ 是连通块数量。

## 题目分析

看完题目，一个很直接的想法是枚举颜色区间，然后去看它的连通块数量有多少。进一步地，我们可以用扫描线的思想枚举颜色区间的右端点 $r$，然后维护一个数组 $c_l$ 表示当颜色区间为 $[l,r]$ 时的连通块数量。但是，我们发现如果直接这样做需要考虑非常多的细节，于是我们考虑利用一个工具来使求解问题变得更加简便。在网格图中，有一个常见套路就是利用平面图欧拉公式 $V-E+F=c$，而 $V$、$E$ 的维护都是非常显然的，于是我们考虑如何维护 $F$。

### 维护 $F$

在一般的网格图中，$F$ 就是 $2 \times 2$ 的四连通小方格的数量，这是非常好维护的。然而在本题中 $F$ 不只有这一个来源。由于画布是环状的，所以当扫描线加入的点形成下面这样的贯穿 $1$ 到 $n$ 的通路时，平面图上就会又多一个面。

![](https://cdn.luogu.com.cn/upload/image_hosting/fsuibuv5.png)

然而我们其实很难将通路形成的面并入普通的四连通小方格进行维护，思路似乎就在这里断了。不过好消息是一旦形成了通路，平面图上的连通块就一定只有一个。如果我们不计算通路形成的面的贡献，我们算出来的连通块数量就会是 $0$，这样的话我们只需要将 $0$ 个连通块的答案并入 $1$ 个连通块的答案即可。

总结一下 $V$、$E$、$F$ 的维护方法，发现只需要一棵线段树就行。

## AC代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define all(a) a.begin(), a.end()
#define fr first
#define sc second
#define mkp make_pair
#define my_assert(cond, msg) do { \
	if((!cond)) { \
		cerr << "Assertion failed in" << __FILE__ << " line " << __LINE__ << ": " << msg; \
		abort(); \
	} \
} while(0)
using ll = long long;
using ull = unsigned long long;
using int128 = __int128;
using uint128 = unsigned __int128;
using db = double;
using ldb = long double;
using pii = pair<int, int>;

const int N = 5e5 + 10, INF = 1e9;
int n, m, a[2][N];
pii pos[N];

pii getpre(pii p) {
	auto [x, y] = p;
	return {x, y == 1 ? n : y - 1};
}
pii getnxt(pii p) {
	auto [x, y] = p;
	return {x, y == n ? 1 : y + 1};
}
pii getother(pii p) {
	auto [x, y] = p;
	return {x ^ 1, y};
}

namespace SGT {
	#define lc(u) u << 1
	#define rc(u) u << 1 | 1
	struct node {
		int tag;
		array<int, 15> mi, cnt;
		node() : tag(0) {
			fill(all(mi), INF);
			fill(all(cnt), 0);
		}

		node& operator +=(const node &x) {
			array<pii, 25> val;
			int i = 0, j = 0, k = 0;
			while(i <= m && j <= m) {
				if(mi[i] <= x.mi[j]) val[k++] = {mi[i], cnt[i++]};
				else val[k++] = {x.mi[j], x.cnt[j++]};
			}
			while(i <= m) val[k++] = {mi[i], cnt[i++]};
			while(j <= m) val[k++] = {x.mi[j], x.cnt[j++]};
			int tot = 0;
			mi[0] = val[0].fr, cnt[0] = val[0].sc;
			for(int i = 1; i <= (m << 1); i++) {
				if(val[i].fr != val[i - 1].fr) {
					tot++;
					if(tot > m) break;
					mi[tot] = val[i].fr, cnt[tot] = val[i].sc;
				}
				else cnt[tot] += val[i].sc;
			}
			for(int i = tot + 1; i <= m; i++) mi[i] = INF, cnt[i] = 0;
			return *this;
		}
		node operator +(const node &x)const {
			return node(*this) += x;
		}
	} bt[N << 2];

	void pushup(int u) {
		int tmp = bt[u].tag;
		bt[u] = bt[lc(u)] + bt[rc(u)];
		bt[u].tag = tmp;
	}

	void add(int u, int val) {
		bt[u].tag += val;
		for(int i = 0; i <= m; i++)
			if(bt[u].mi[i] != INF) bt[u].mi[i] += val;
	}

	void pushdown(int u) {
		if(bt[u].tag) {
			add(lc(u), bt[u].tag);
			add(rc(u), bt[u].tag);
			bt[u].tag = 0;
		}
	}

	void build(int u = 1, int l = 1, int r = n << 1) {
		if(l == r) {
			bt[u].mi[0] = 0, bt[u].cnt[0] = 1;
			return;
		}
		int mid = l + r >> 1;
		build(lc(u), l, mid);
		build(rc(u), mid + 1, r);
		pushup(u);
	}

	void modify(int ql, int qr, int val, int u = 1, int l = 1, int r = n << 1) {
		if(l >= ql && r <= qr) {
			add(u, val);
			return;
		}
		pushdown(u);
		int mid = l + r >> 1;
		if(ql <= mid) modify(ql, qr, val, lc(u), l, mid);
		if(qr > mid) modify(ql, qr, val, rc(u), mid + 1, r);
		pushup(u);
	}

	node query(int ql, int qr, int u = 1, int l = 1, int r = n << 1) {
		if(l >= ql && r <= qr) return bt[u];
		pushdown(u);
		int mid = l + r >> 1;
		node ans;
		if(ql <= mid) ans += query(ql, qr, lc(u), l, mid);
		if(qr > mid) ans += query(ql, qr, rc(u), mid + 1, r);
		return ans;
	}

	void print(int u = 1, int l = 1, int r = n << 1) {
		cerr << "a " << l << ' ' << r << '\n';
		for(int i = 0; i <= m; i++) cerr << bt[u].mi[i] << ' ';
		cerr << '\n';
		for(int i = 0; i <= m; i++) cerr << bt[u].cnt[i] << ' ';
		cerr << '\n';
		if(l == r) return;
		pushdown(u);
		int mid = l + r >> 1;
		print(lc(u), l, mid);
		print(rc(u), mid + 1, r);
	}

	#undef lc(u)
	#undef rc(u)
}

void solve() {
	cin >> n >> m;
	for(int i = 0; i < 2; i++) {
		for(int j = 1; j <= n; j++) {
			cin >> a[i][j];
			pos[a[i][j]] = {i, j};
		}
	}

	SGT::build();
	array<ll, 20> ans{};
	// V - E + F = c
	for(int i = 1; i <= (n << 1); i++) {
		// cerr << "f " << i << '\n';
		// V
		auto [x, y] = pos[i];
		SGT::modify(1, i, 1);
		// cerr << "b\n";
		// SGT::print();

		// E
		array<pii, 5> p({getpre(pos[i]), getnxt(pos[i]), getother(pos[i]), getother(getpre(pos[i])), getother(getnxt(pos[i]))});
		bitset<5> flg;
		for(int j = 0; j < 5; j++) {
			flg[j] = a[p[j].fr][p[j].sc] <= i;
			// cerr << "e " << i << ' ' << j << ' ' << p[j].fr << ' ' << p[j].sc << ' ' << flg[j] << '\n';
			if(j < 3 && flg[j]) SGT::modify(1, a[p[j].fr][p[j].sc], -1);
		}
		// cerr << "c\n";
		// SGT::print();

		// F
		if(flg[0] && flg[2] && flg[3]) {
			int val = min({a[p[0].fr][p[0].sc], a[p[2].fr][p[2].sc], a[p[3].fr][p[3].sc]});
			// cerr << "g " << val << '\n';
			SGT::modify(1, val, 1);
		}
		if(flg[1] && flg[2] && flg[4]) {
			int val = min({a[p[1].fr][p[1].sc], a[p[2].fr][p[2].sc], a[p[4].fr][p[4].sc]});
			// cerr << "h " << val << '\n';
			SGT::modify(1, val, 1);
		}
		// cerr << "d\n";
		// SGT::print();

		auto cur = SGT::query(1, i);
		for(int j = 0; j <= m; j++)
			if(cur.mi[j] <= m) ans[cur.mi[j] ? cur.mi[j] : 1] += cur.cnt[j];
	}

	for(int i = 1; i <= m; i++) cout << ans[i] << ' ';
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T = 1;
	// cin >> T;
	while(T--) solve();
	return 0;
}
```
