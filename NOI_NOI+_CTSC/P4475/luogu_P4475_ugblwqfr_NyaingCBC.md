## 思路分析

首先，不难想到其实每个人可接受的区间都是一个半平面，而只有分散在这个半平面内的才能被接受。

其实直接维护半平面并不好整，但是如果我们可以尽可能将完全在半平面的部分分成尽可能少的可统计部分的话，那时间复杂度就能降下来。

而显然，一个 $k=2$ 的 KD\_tree 就比较满足要求。

KD\_tree 中的每一个节点对应一个大的矩形区间。又因为可接受的区间都是一个半平面，所以如果这个矩形端点全部都在半平面中，那这个矩形也全部都在。反之亦然。

虽然这样其实并没有时间复杂度保证，可以退化到 $n^2$，但是，题面曾经说过：

> 保证数据用某种方式随机生成。

那就随便玩了。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n, m, a, b, c;
inline void tmin(int& l, const int r) { (l > r) && (l = r); }
inline void tmax(int& l, const int r) { (l < r) && (l = r); }
using ini = initializer_list<int>;
template<const int wd>
struct pos {
	int p[wd];
	pos<wd>() { memset(p, 0, sizeof p); }
	pos<wd>(ini pv) {
		memcpy(p, pv.begin(), pv.size() << 3);
	}
	inline bool operator<(const pos<wd>& r) const {
		for (int i = 0;i != wd;++i)
			if (p[i] != r.p[i]) return p[i] < r.p[i];
		return 1;
	}
	inline bool operator==(const pos<wd>& r) const {
		for (int i = 0;i != wd;++i)
			if (p[i] != r.p[i]) return 0;
		return 1;
	}
};
template<const int wd>
inline bool ninter(const pos<wd>& alu, const pos<wd>& ard, const pos<wd>& blu, const pos<wd>& brd) {
	for (int i = 0;i != wd;++i) 
		if (blu.p[i] > ard.p[i] || alu.p[i] > brd.p[i]) return 1;
	return 0;
}
template<const int wd>
inline bool finter(const pos<wd>& alu, const pos<wd>& ard, const pos<wd>& blu, const pos<wd>& brd) {
	for (int i = 0;i != wd;++i)
		if (blu.p[i] < alu.p[i] || brd.p[i] > ard.p[i]) return 0;
	return 1;
}
template<const int wd>
class kdtree {
	struct node {
		pos<wd> np, lu, rd;
		int ls, rs, v, sm, f;
		node() :ls(0), rs(0), v(0), sm(0), f(0) {};
	}re[50005];
	int rt[50]; stack<int>ps;
	vector<pair<pos<wd>, int>>mt;
	inline void ret(int p) { ps.emplace(p); }
	inline int get() {
		int p = ps.top(); ps.pop();
		memset(&re[p], 0, sizeof(re[p]));
		return p;
	}
	inline void pup(int p) {
		re[p].sm = re[re[p].ls].sm + re[re[p].rs].sm + re[p].v;
		re[p].lu = re[p].rd = re[p].np;
		for (int i = 0;i != wd;++i) {
			if (re[p].ls)
				tmin(re[p].lu.p[i], re[re[p].ls].lu.p[i]),
				tmax(re[p].rd.p[i], re[re[p].ls].rd.p[i]);
			if (re[p].rs)
				tmin(re[p].lu.p[i], re[re[p].rs].lu.p[i]),
				tmax(re[p].rd.p[i], re[re[p].rs].rd.p[i]);
		}
	}
	inline void getall(int p) {
		mt.emplace_back(re[p].np, re[p].v);
		if (re[p].ls) getall(re[p].ls);
		if (re[p].rs) getall(re[p].rs);
		ret(p);
	}
	inline int build(int l, int r, int cf) {
		if (l > r) return 0;
		int p = get();
		if (l == r) {
			re[p].np = mt[l].first;
			re[p].v = mt[l].second;
			re[p].f = cf;
			pup(p); return p;
		}
		int md = l + r >> 1;
		nth_element(mt.begin() + l, mt.begin() + md, mt.begin() + r + 1,
			[&](const pair<pos<wd>, int>& l, const pair<pos<wd>, int>& r) {
				return l.first.p[cf] < r.first.p[cf];
			});
		re[p].np = mt[md].first;
		re[p].v = mt[md].second;
		re[p].f = cf; cf = (cf + 1) % wd;
		re[p].ls = build(l, md - 1, cf);
		re[p].rs = build(md + 1, r, cf);
		pup(p); return p;
	}
	inline bool check(int x, int y) {
		return (long long)a * x + (long long)b * y < c;
	}
	inline int que(int p) {
		if (!p) return 0;
		int cn = 0, ret = 0;
		cn += check(re[p].lu.p[0], re[p].lu.p[1]);
		cn += check(re[p].rd.p[0], re[p].lu.p[1]);
		cn += check(re[p].rd.p[0], re[p].rd.p[1]);
		cn += check(re[p].lu.p[0], re[p].rd.p[1]);
		if (!cn) return 0;
		if (cn == 4) return re[p].sm;
		if (check(re[p].np.p[0], re[p].np.p[1])) ret += re[p].v;
		ret += que(re[p].ls); ret += que(re[p].rs);
		return ret;
	}
public:
	inline void init() {
		memset(rt, 0, sizeof rt);
		for (int i = 50000;i;i--) ret(i);
	}
	inline void add(int x, int y, int v) {
		int lp = 0; mt.emplace_back(ini{ x, y }, v);
		while (rt[lp]) getall(rt[lp]), rt[lp] = 0, lp++;
		sort(mt.begin(), mt.end());
		int j = -1;
		for (int i = 0;i != mt.size();++i)
			if (j != -1 && mt[i].first == mt[j].first)
				mt[j].second += mt[i].second;
			else mt[++j] = mt[i];
		rt[lp] = build(0, j, 0); mt.clear();
	}
	inline int que() {
		int ret = 0;
		for (int i = 0;i != 30;++i)
			ret += que(rt[i]);
		return ret;
	}
}; kdtree<2>kdt;
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> m; kdt.init();
	for (int i = 1;i <= n;++i)
		cin >> a >> b >> c, kdt.add(a, b, c);
	for (int i = 1;i <= m;++i)
		cin >> a >> b >> c, cout << kdt.que() << endl;
}
```
