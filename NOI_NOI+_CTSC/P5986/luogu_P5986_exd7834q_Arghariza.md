显然的贪心策略，每次选能吃范围内的最大的吃掉。如果不能达到 $k$ 就寄了。

所以记目前鲨鱼大小为 $s$，找到 $s$ 的后继 $t$（比 $s$ 大的鱼中最小的）。定义吃“一轮”表示在大小为 $s$ 时吃掉某些**目前**能吃的大小 $<s$ 的鱼以达到 $t+1$。不妨假设 $t<k$，如果 $s$ 这一轮无法到达 $t+1$ 就显然无解（目前能吃的鱼的集合不变）；否则下一轮结束后 $s$ 至少翻倍（因为接下来能吃掉 $t$）。

所以我们只关心从 $s$ 开始吃一轮的过程，而过程数是 $O(\log w)$ 的，直接模拟每次过程即可。需要查询 $s$ 的后继以及大小在某个范围之内所有鱼的大小之和，还要快速找到最小的满足条件的后缀，可以线段树上二分解决，但由于鱼的大小可以重复，平衡树会好写很多。

复杂度 $O(n\log n\log w)$。

```cpp
// Problem: P5986 [PA2019] Szprotki i szczupaki
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P5986
// Memory Limit: 125 MB
// Time Limit: 7000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
#define pb emplace_back
#define mt make_tuple
#define mp make_pair
#define fi first
#define se second

using namespace std;
typedef long long ll;
typedef pair<int, int> pi;
typedef tuple<int, int, int> tu;
bool Med;

mt19937 rnd(time(0));
const int N = 3e5 + 300;
const ll inf = 1e18;

int n, q, rt, tot;
vector<int> op;

struct fhq {
	ll vl, su;
	int sz, id, lc, rc;
	fhq () { }
	fhq (int _sz, ll _su, ll _v, int _i, int _l, int _r) : 
		sz(_sz), su(_su), vl(_v), id(_i), lc(_l), rc(_r) { }
} tr[N << 1];

#define ls tr[x].lc
#define rs tr[x].rc

int mk(ll c) { return tr[++tot] = fhq(1, c, c, rnd(), 0, 0), tot; }
void pup(int x) { tr[x].sz = tr[ls].sz + tr[rs].sz + 1, tr[x].su = tr[ls].su + tr[rs].su + tr[x].vl; }

int mrg(int x, int y) {
	if (!x || !y) return x | y;
	if (tr[x].id < tr[y].id) return rs = mrg(rs, y), pup(x), x;
	else return tr[y].lc = mrg(x, tr[y].lc), pup(y), y;
}

void splv(int x, ll v, int &l, int &r) {
	if (!x) return l = r = 0, void();
	if (tr[x].vl <= v) l = x, splv(rs, v, rs, r);
	else r = x, splv(ls, v, l, ls);
	pup(x);
}

void spls(int x, ll v, int &l, int &r) {
	if (!x) return l = r = 0, void();
	if (tr[rs].su < v) r = x, spls(ls, v - tr[rs].su - tr[x].vl, l, ls);
	else l = x, spls(rs, v, rs, r);
	pup(x);
}

ll gmn(int x) {
	if (!x) return inf;
	if (!ls) return tr[x].vl;
	return gmn(ls);
}

void ins(ll v) { int x, y; splv(rt, v, x, y), rt = mrg(mrg(x, mk(v)), y); }
void del(ll v) { int x, y, z; splv(rt, v, y, z), splv(y, v - 1, x, y), y = mrg(tr[y].lc, tr[y].rc), rt = mrg(mrg(x, y), z); }

int qry(ll l, ll r) {
	int res = 0;
	while (l < r) {
		int x, y, z;
		splv(rt, l - 1, x, y);
		if (!x) break;
		ll k = min(r, gmn(y) + 1) - l;
		spls(x, k, x, z), op.pb(z), rt = mrg(x, y);
		if (tr[z].su < k) break;
		res += tr[z].sz, l += tr[z].su;
	}
	while (!op.empty()) {
		int x = op.back(), y, z; op.pop_back();
		if (!x) continue;
		splv(rt, tr[x].vl, y, z);
		rt = mrg(mrg(y, x), z);
	}
	if (l < r) return -1;
	return res;
}

void solve() {
	cin >> n; ll w;
	for (int i = 1; i <= n; i++) 
		cin >> w, ins(w);
	cin >> q;
	while (q--) {
		int o; ll x, y; cin >> o >> x;
		if (o == 1) cin >> y, cout << qry(x, y) << '\n';
		else if (o == 2) ins(x);
		else del(x);
	}
}

bool Mbe;
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cerr << (&Med - &Mbe) / 1048576.0 << " MB\n";
	#ifdef FILE
		freopen("1.in", "r", stdin);
		freopen("1.out", "w", stdout);
	#endif
	int T = 1;
	// cin >> T;
	while (T--) solve();
	cerr << (int)(1e3 * clock() / CLOCKS_PER_SEC) << " ms\n";
	return 0;
}
```
