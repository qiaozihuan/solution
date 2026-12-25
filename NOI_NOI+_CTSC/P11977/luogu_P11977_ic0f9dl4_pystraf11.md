# Description
给定一个网格，左下角为 $(1,1)$，记从左往右第 $a$ 格，从下往上第 $b$ 格的坐标为 $(a,b)$。定义第 $v$ 方向为正东方向逆时针旋转 $v\times 45^{\circ}$ 后的方向。

平面上有 $n$ 个平行于坐标轴的矩形，左下角为 $(x_1,y_1)$，右上角为 $(x_2,y_2)$。

给定 $m$ 次操作 $(v,i,d)$，表示将第 $i$ 个矩形向第 $v$ 方向移动 $d$ 格，并保留移动每一格后得到的矩形。

执行完所有操作后，回答 $q$ 次查询 $(x,y)$，输出包含坐标 $(x,y)$ 的矩形有几个。

# Limitations
$1\le n\le 2.5\times 10^5$

$0\le m\le 2.5\times 10^5$

$1\le q\le 2.5\times 10^5$

$0\le v\le 7,1\le i\le n$

$1\le d\le 2.5\times 10^5$

**保证所有坐标始终在** $[1,2.5\times 10^5]$。

$8\text{s},1024\text{MB}$

# Solution
先差分一下，变成 $8$ 个方向的线段加，求前缀矩形和。并且 $8$ 种情况可以归结为 $4$ 种：$(+d,+0),(+d,+d),(+0,+d),(-d,+d)$。

对于第一种，扫描线扫不变的 $y$ 轴，用支持区间加，区间求和的 `BIT` 维护 $x$ 轴即可，每次把 $X\le x\le X+d$ 加上 $1$ 然后查 $x\le X$ 的和。

对于第二种，注意到线段 $x$ 与 $y$ 的差不变，考虑变换坐标。

- 变换为 $(y,x-y)$，在区域 $x-y\le X-Y,y\le Y$ 内 $x\le X$ 自动满足。
- 变换为 $(x,y-x)$，在区域 $y-x<Y-X,x\le X$ 内 $y<Y$ 也满足。

这两块拼起来就是答案，虽然变换后是梯形，但显然三角形那一块不会有线段经过，忽略掉即可。对于后两种，分别把坐标变换成 $(y,x),(y,-x)$ 即可对应到上述两种情况。时间复杂度单 $\log$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

constexpr int K = 5e5 + 10;
using pii = pair<int, int>;

inline int lowbit(int x) {
	return x & (-x);
}

struct Fenwick {
	int n;
	vector<i64> c1, c2;
	
	inline Fenwick() {}
	inline Fenwick(int _n): n(_n) { c1.resize(n), c2.resize(n); }
	
	inline void add(int x, i64 k) {
		for (int i = x + 1; i <= n; i += lowbit(i)) {
			c1[i - 1] += k;
			c2[i - 1] += k * x;
		}
	}
	
	inline i64 ask(int x) {
		i64 res = 0;
		for (int i = x + 1; i; i -= lowbit(i)) {
			res += c1[i - 1] * (x + 1) - c2[i - 1];
		}
		return res;
	}
	
	inline void update(int l, int r, i64 v) {
		add(l, v);
		add(r + 1, -v);
	}
	
	inline i64 sum(int l, int r) {
		return ask(r) - ask(l - 1);
	}
};

struct Node {
	pii r1, r2; int d;
	Node(){}
	Node(pii r1, pii r2, int d): r1(r1), r2(r2), d(d) {}
};

pii move(pii a, int v, int d) {
	if (v == 0) return {a.first + d, a.second};
	if (v == 1) return {a.first + d, a.second + d};
	if (v == 2) return {a.first, a.second + d};
	if (v == 3) return {a.first - d, a.second + d};
	if (v == 4) return {a.first - d, a.second};
	if (v == 5) return {a.first - d, a.second - d};
	if (v == 6) return {a.first, a.second - d};
	return {a.first + d, a.second - d}; 
}

struct Solver {
	vector<vector<pair<pii, int>>> mdf;
	vector<vector<pii>> qry;
	vector<i64> answer;
	
	void init() {
		mdf.assign(2 * K, {});
		qry.assign(2 * K, {});
	}
	
	void modify(pii c, int d, int x) {
		mdf[c.first + K].push_back({{c.second + K, c.second + d - 1 + K}, x});
	}
	
	void query(pii c, int id) {
		qry[c.first + K].push_back({c.second + K, id});
	}
	
	void solve() {
		Fenwick bit(2 * K);
		for (int i = 0; i < 2 * K; i++) {
			for (auto [j, v] : mdf[i]) bit.update(j.first, j.second, v);
			for (auto [j, id] : qry[i]) answer[id] += bit.ask(j);
		}
	}
};

vector<i64> count_enclosing_rectangle(vector<pii> R1, vector<pii> R2, vector<int> V, vector<int> I, vector<int> D, vector<pii> P) {
	int n = R1.size(), m = V.size(), q = P.size();
	vector<Node> Q[4];
	for (int i = 0; i < n; i++) Q[0].emplace_back(R1[i], R2[i], 1);
	for (int i = 0; i < m; i++) {
		int id = I[i] - 1, d = D[i], v = V[i];
		if (v < 4) {
			Q[v].emplace_back(move(R1[id], v, 1), move(R2[id], v, 1), d);
			R1[id] = move(R1[id], v, d), R2[id] = move(R2[id], v, d);
		}
		else {
			Q[v - 4].emplace_back(move(R1[id], v, d), move(R2[id], v, d), d);
			R1[id] = move(R1[id], v, d), R2[id] = move(R2[id], v, d);
		}
	}
	
	Solver solver;
	solver.answer.resize(q);
	
	auto straight = [&](vector<Node>& rect, vector<pii>& qry) {
		solver.init();
		for (auto m : rect) {
			auto [xl, yl] = m.r1;
			auto [xr, yr] = m.r2;
			int d = m.d;
			
			solver.modify({yl, xl}, d, 1);
			solver.modify({yl, xr + 1}, d, -1);
			solver.modify({yr + 1, xl}, d, -1);
			solver.modify({yr + 1, xr + 1}, d, 1);
		}
		
		for (int i = 0; i < q; i++) {
			auto [x, y] = qry[i];
			solver.query({y, x}, i);
		}
		solver.solve();
	};
	
	auto diagonal = [&](vector<Node>& rect, vector<pii>& qry) {
		// first half
		solver.init();
		for (auto m : rect) {
			auto [xl, yl] = m.r1;
			auto [xr, yr] = m.r2;
			int d = m.d;
			
			solver.modify({xl - yl, yl}, d, 1);
			solver.modify({xl - yr - 1, yr + 1}, d, -1);
			solver.modify({xr + 1 - yl, yl}, d, -1);
			solver.modify({xr - yr, yr + 1}, d, 1);
		}
		
		for (int i = 0; i < q; i++) {
			auto [x, y] = qry[i];
			solver.query({x - y, y}, i);
		}
		solver.solve();
		
		// second half
		solver.init();
		for (auto m : rect) {
			auto [xl, yl] = m.r1;
			auto [xr, yr] = m.r2;
			int d = m.d;
			
			solver.modify({yl - xl, xl}, d, 1);
			solver.modify({yr + 1 - xl, xl}, d, -1);
			solver.modify({yl - xr - 1, xr + 1}, d, -1);
			solver.modify({yr - xr, xr + 1}, d, 1);
		}
		
		for (int i = 0; i < q; i++) {
			auto [x, y] = qry[i];
			solver.query({y - x - 1, x}, i);
		}
		solver.solve();
	};
	
	// case 0 : (+1, +0)
	auto case0 = [&]() {
		auto rect = Q[0];
		auto qry = P;
		straight(rect, qry);
	};

    // case 1 : (+1, +1)
	auto case1 = [&]() {
		auto rect = Q[1];
		auto qry = P;
		diagonal(rect, qry);
	};
	
	// case 2 : (+0, +1)
	auto case2 = [&]() {
		auto rect = Q[2];
		auto qry = P;
		
		for (auto &m : rect) {
			tie(m.r1, m.r2) = make_pair(
				pii(m.r1.second, m.r1.first),
				pii(m.r2.second, m.r2.first)
			);
		}
		
		for (auto &m : qry) {
			tie(m.first, m.second) = pii(m.second, m.first);
		}
		straight(rect, qry);
	};
	
	// case 3 : (-1, +1)
	auto case3 = [&]() {
		auto rect = Q[3];
		auto qry = P;
		for (auto &m : rect) {
			tie(m.r1, m.r2) = make_pair(
				pii(m.r1.second, -m.r2.first),
				pii(m.r2.second, -m.r1.first)
			);
		}
		
		for (auto &m : qry) {
			tie(m.first, m.second) = pii(m.second, -m.first);
		}
		diagonal(rect, qry);
	};
	
	case0(), case1(), case2(), case3();
	return solver.answer;
}
```
::::
