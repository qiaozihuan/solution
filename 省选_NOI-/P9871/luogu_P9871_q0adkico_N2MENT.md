P9871

---

#### 这段是鲜花

还没开题解通道（吗）。

纪念一下简单到能让笨蛋切掉的 T4。

考试前一天跟 dhf 立 flag 说明天最长代码 $\texttt{3KB}$，考完一看 $\texttt{2.99KB}$。

连续两年都是线段树板子，对于我这种啥也不会滴十分友好。

不知道会不会退役，反正现在我只负责睡觉，写篇题解应付一下正在逝去的青春。

---

#### 这段是题解

忘记什么时候了，考场发现自己不会 T3，果断开 T4。

一个很长的序列，很多区间的贡献，一些奇怪的限制，以及电脑前的笨蛋，一看就是线段树优化 dp（吗），不知道，猜的，于是乱糊一个 $O(nm)$ 暴力 dp，发现过了三个样例，套上线段树就过了全部大样例。

总之就是非常简单，先按照右端点为第一关键字，左端点为第二关键字排个序。设 $f_i$ 表示最后一次从 $i$ 开始打卡到 $r$ 的答案（为了方便处理没有算上最后一次的代价）。

我们看看从上一个区间转移过来会改变什么，首先从 $\forall i \in (r - k,l],f_i\longleftarrow f_i + v$，对应了必须走这段区间，顺便更新我们的答案，即钦定这是最后一个走的区间，那么 $ans \longleftarrow \max\{ans,\max_{i\in(r - k,l]}\{f_i - d(r - i + 1)\}\}$。但我们也可能新开始一段打卡，或者不走这段区间，所以我们更新的时候也要更新 $[r+2,n]$ 的这段区域，让 $f_i \longleftarrow \max\{f_i,\max_{i\in(r - k,l]}\{f_i - d(r - i + 1)\}\}$，表示我们要新开始一个段。

于是我们存一下 $f_i + d\cdot i$，实现区间求最大值，区间加，由于我们右端点一直右移，所以后面的取 $\max$ 操作也只需要区间加法。

总之就是看起来很对，离散化一下就变成了 $O(m\log m)$，不知道为啥同学说 $O(n\log n)$ 之类的神必东西是一眼的。

---

#### 这段是代码

考场写的，有些地方实现很奇怪。

```cpp
//terrible! it passed all samples 
//i hope it can get 100pts
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const int maxm = 1e5 + 10;
const int maxn = 3 * maxm;
class SegTree {//modify range add, query range max
public:
	ll tr[maxn << 2], lazy[maxn << 2];
	void __getmax(ll& x, ll y) {
		if(x < y) x = y;
	}
	void __update(int k) {
		tr[k] = max(tr[k << 1], tr[k << 1 | 1]);
	}
	void __push(int k) {
		if(!lazy[k]) return;
		tr[k << 1] += lazy[k];
		tr[k << 1 | 1] += lazy[k];
		lazy[k << 1] += lazy[k];
		lazy[k << 1 | 1] += lazy[k];
		lazy[k] = 0;
		return;
	}
	void modify(int k, int l, int r, int L, int R, ll val) {
		if(L <= l && r <= R) {
			tr[k] += val;
			lazy[k] += val;
			return;
		}
		__push(k);
		int mid = (l + r) >> 1;
		if(L <= mid) modify(k << 1, l, mid, L, R, val);
		if(R > mid) modify(k << 1 | 1, mid + 1, r, L, R, val);
		__update(k);
	}
	ll query(int k, int l, int r, int L, int R) {
		if(L <= l && r <= R) return tr[k];
		__push(k);
		int mid = (l + r) >> 1;
		ll res = INT64_MIN;
		if(L <= mid) __getmax(res, query(k << 1, l, mid, L, R));
		if(R > mid) __getmax(res, query(k << 1 | 1, mid + 1, r, L, R));
		return res;
	}
	void build(int k, int l, int r, const vector<int>& num, int d) {
		lazy[k] = 0;
		if(l == r) {
			tr[k] = (ll)d * num[l - 1];
			return;
		}
		int mid = (l + r) >> 1;
		build(k << 1, l, mid, num, d);
		build(k << 1 | 1, mid + 1, r, num, d);
		__update(k);
	}
}sgt;
int n, m, k, d;
class Rew {
public:
	int l, r, w;
	Rew() = default;
	Rew(int l, int r, int w) : l(l), r(r), w(w) {}
};
vector<Rew> q;
vector<int> num;
ll ans;
void Solve() {
	q.clear();
	num.clear();
	cin >> n >> m >> k >> d;
	for(int i = 1; i <= m; i++) {
		int x, y, v;
		cin >> x >> y >> v;
		if(y > k) continue;
		q.emplace_back(x - y + 1, x, v);
		int l = x - y + 1;
		int r = x;
		num.emplace_back(max(1, r - k + 1));
		num.emplace_back(l);
		if(r + 2 <= n) num.emplace_back(r + 2);
	}
	num.emplace_back(n);
	sort(q.begin(), q.end(), [](Rew a, Rew b) {
		if(a.r != b.r) return a.r < b.r;
		return a.l < b.l;
	});
	sort(num.begin(), num.end());
	num.resize(unique(num.begin(), num.end()) - num.begin());
	int lim = num.size();
	sgt.build(1, 1, lim, num, d);
	ans = 0;
	for(auto cur : q) {
		int& l = cur.l, & r = cur.r, & w = cur.w;
		int xl = lower_bound(num.begin(), num.end(), max(1, r - k + 1)) - num.begin() + 1;
		int xr = lower_bound(num.begin(), num.end(), l) - num.begin() + 1;
		sgt.modify(1, 1, lim, xl, xr, w);
		ll res = sgt.query(1, 1, lim, xl, xr);
		ll mx = res - (ll)d * (r + 1);
		ans = max(ans, res - (ll)d * (r + 1));
		if(r + 2 > n) continue;
		xl = lower_bound(num.begin(), num.end(), r + 2) - num.begin() + 1;
		xr = lower_bound(num.begin(), num.end(), n) - num.begin() + 1;
		res = sgt.query(1, 1, lim, xr, xr) - (ll)d * n;
		if(mx > res) sgt.modify(1, 1, lim, xl, xr, mx - res);
	}
	cout << ans << '\n';
}
int main() {
// 	freopen("run.in", "r", stdin);
// 	freopen("run.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int c, t;
	cin >> c >> t;
	while(t--) Solve();
}
```
