首先考虑性质 C，发现每个询问只关心一个加入操作，考虑在线段树上做。将询问离线下来放在叶子上，每个节点记录其管辖区间内“所有询问的 $b$ 与这个询问所在叶子对应的食品店的队伍长度 $len$ 的差”的最小值 $dist$。

执行加入操作时如果发现这个节点的 $dist$ 比操作的 $k$ 还大就直接打 tag，否则分辨左右子节点的 $dist$ 和 $k$ 的大小关系并决策是打 tag 还是再递归下去，递归到子节点时把能回答的询问回答了然后更新 $dist$ 和 $len$。

下面认为 $nmq$ 同阶。

这个复杂度是对的是因为操作时每个有贡献的询问对时间的贡献比正常线段树至多多 $O(\log{n})$，而且在贡献完后就被删了，而询问只有 $O(n)$ 个，所以所有询问有至多 $O(n\log{n})$ 的贡献，然后区间减肯定是 $O(n\log{n})$，所以复杂度是对的。

下面考虑怎么推广到有离开操作，发现如果人都不离开那么询问的 $k$ 与那个被询问的人之间的距离就是询问之前离开的总人数。所以我们再开一棵线段树，叶子节点记录正常情况下队伍的长度 $len1$ 和如果忽略所有离开操作队伍的长度 $len2$，一个询问出现时把它的 $b$ 加上 $len1$ 与 $len2$ 的差就行了，如果 $b$ 比 $len1$ 大，就说明当前队伍不够长，记录一下最后输出 0 即可。

重点是 tag，分为三种，对 $len1$ 的加 tag、对 $len1$ 的减 tag 和对 $len2$ 的加 tag，最后一种只关心加入操作，相信大家都会，下面将第一种 tag 称为加，第二种 tag 称为减，将一个 tag 打到一个节点上称为遇上。那么减遇上减是合并，减遇上加也是合并，只需要判断一下合并后是加还是减就行，加遇上加是合并，主要是加遇上减，不能直接合并，因为减的时候可能会把队列删空而 tag 还没用完，这时直接合并就会导致最后队列长度变长，所以我们需要把这里的减先 push 下去，因为减遇到任何 tag 都能合并，所以复杂度是对的，每次加入或离开操作都是 $O(n\log{n})$，所以总复杂度是 $O(n\log{n})$。

下面给出代码，先介绍的是 seg2，后介绍的是 seg1。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 5e18
using namespace std;

int n, m, q;
int ans[250010];
bool fin[250010];
struct op {
	int t;
	int l, r, c, k, a, b;
}ops[250010];
struct query {
	int b, id;
	bool operator<(const query& qq)const {
		return b > qq.b;
	}
};
vector<query> qs[250010];

struct Segtree1 {
	struct node {
		bool lf;
		int len1;
		int add1, sub1, add2;
	}t[1000010];
	void check(int p) {
		if (!t[p].lf) return;
		if (t[p].add1) t[p].len1 += t[p].add1;
		else t[p].len1 = max(t[p].len1 - t[p].sub1, 0ll);
		t[p].add1 = t[p].sub1 = 0;
	}
	void build(int p, int l, int r) {
		if (l == r) {
			t[p].lf = 1;
			return;
		}
		int mid = (l + r) >> 1;
		build(p << 1, l, mid);
		build(p << 1 | 1, mid + 1, r);
	}
	void pushdown(int p) {
		if (t[p].add2) {
			t[p << 1].add2 += t[p].add2;
			t[p << 1 | 1].add2 += t[p].add2;
			t[p].add2 = 0;
		}
		if (t[p].add1) {
			if (t[p << 1].sub1) pushdown(p << 1);
			t[p << 1].add1 += t[p].add1;
			if (t[p << 1 | 1].sub1) pushdown(p << 1 | 1);
			t[p << 1 | 1].add1 += t[p].add1;
			t[p].add1 = 0;
		}
		if (t[p].sub1) {
			if (t[p << 1].sub1) t[p << 1].sub1 += t[p].sub1;
			else if (t[p << 1].add1 >= t[p].sub1) t[p << 1].add1 -= t[p].sub1;
			else t[p << 1].sub1 = t[p].sub1 - t[p << 1].add1, t[p << 1].add1 = 0;

			if (t[p << 1 | 1].sub1) t[p << 1 | 1].sub1 += t[p].sub1;
			else if (t[p << 1 | 1].add1 >= t[p].sub1) t[p << 1 | 1].add1 -= t[p].sub1;
			else t[p << 1 | 1].sub1 = t[p].sub1 - t[p << 1 | 1].add1, t[p << 1 | 1].add1 = 0;

			t[p].sub1 = 0;
		}
		check(p << 1);
		check(p << 1 | 1);
	}
	void modify(int p, int l, int r, int ql, int qr, int x, bool flg) {
		if (ql <= l && r <= qr) {
			check(p);
			if (flg) {
				if (t[p].sub1) t[p].sub1 += x;
				else if (t[p].add1 >= x) t[p].add1 -= x;
				else t[p].sub1 = x - t[p].add1, t[p].add1 = 0;
			}
			else {
				if (!t[p].lf && t[p].sub1) pushdown(p);
				t[p].add1 += x;
				t[p].add2 += x;
			}
			check(p);
			return;
		}
		pushdown(p);
		int mid = (l + r) >> 1;
		if (ql <= mid) modify(p << 1, l, mid, ql, qr, x, flg);
		if (mid < qr) modify(p << 1 | 1, mid + 1, r, ql, qr, x, flg);
	}
	pair<int, int> query(int p, int l, int r, int q) {
		if (l == r) {
			return { t[p].add2 ,t[p].len1 };
		}
		pushdown(p);
		int mid = (l + r) >> 1;
		if (q <= mid) return query(p << 1, l, mid, q);
		else return query(p << 1 | 1, mid + 1, r, q);
	}
}seg1;

struct Segtree2 {
	struct node {
		bool lf;
		int len, dist, sub;
	}t[1000010];
	void check(int p) {
		if (!t[p].lf) return;
		t[p].len += t[p].sub;
		t[p].sub = 0;
	}
	void pushup(int p) {
		t[p].dist = min(t[p << 1].dist, t[p << 1 | 1].dist);
	}
	void pushdown(int p) {
		t[p << 1].dist -= t[p].sub;
		t[p << 1].sub += t[p].sub;
		t[p << 1 | 1].dist -= t[p].sub;
		t[p << 1 | 1].sub += t[p].sub;
		t[p].sub = 0;
		check(p << 1);
		check(p << 1 | 1);
	}
	void build(int p, int l, int r) {
		if (l == r) {
			t[p].lf = 1;
			if (qs[l].empty()) t[p].dist = inf;
			else t[p].dist = qs[l].back().b;
			return;
		}
		int mid = (l + r) >> 1;
		build(p << 1, l, mid);
		build(p << 1 | 1, mid + 1, r);
		pushup(p);
	}
	void modify1(int p, int l, int r, int k, int c) {//dist<=k
		if (l == r) {
			check(p);
			while (!qs[l].empty() && t[p].dist <= k) {
				ans[qs[l].back().id] = c;
				qs[l].pop_back();
				if (qs[l].empty()) {
					t[p].dist = inf;
					break;
				}
				t[p].dist = qs[l].back().b - t[p].len;
			}
			t[p].dist -= k;
			t[p].len += k;
			return;
		}
		pushdown(p);
		int mid = (l + r) >> 1;
		if (t[p << 1].dist <= k) modify1(p << 1, l, mid, k, c);
		else modify2(p << 1, l, mid, k, c);
		if (t[p << 1 | 1].dist <= k) modify1(p << 1 | 1, mid + 1, r, k, c);
		else modify2(p << 1 | 1, mid + 1, r, k, c);
		pushup(p);
	}
	void modify2(int p, int l, int r, int k, int c) {
		t[p].dist -= k;
		t[p].sub += k;
		if (l == r) check(p);
	}
	void modify(int p, int l, int r, int ql, int qr, int k, int c) {
		if (ql <= l && r <= qr) {
			if (t[p].dist <= k) modify1(p, l, r, k, c);
			else modify2(p, l, r, k, c);
			return;
		}
		pushdown(p);
		int mid = (l + r) >> 1;
		if (ql <= mid) modify(p << 1, l, mid, ql, qr, k, c);
		if (mid < qr) modify(p << 1 | 1, mid + 1, r, ql, qr, k, c);
		pushup(p);
	}
}seg2;

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> q;
	for (int i = 1; i <= q; i++) {
		int t;
		cin >> t;
		ops[i].t = t;
		if (t == 1) cin >> ops[i].l >> ops[i].r >> ops[i].c >> ops[i].k;
		else if (t == 2) cin >> ops[i].l >> ops[i].r >> ops[i].k;
		else cin >> ops[i].a >> ops[i].b;
	}
	int cnt = 0;
	seg1.build(1, 1, n);
	for (int i = 1; i <= q; i++) {
		if (ops[i].t == 1) seg1.modify(1, 1, n, ops[i].l, ops[i].r, ops[i].k, 0);
		else if (ops[i].t == 2) seg1.modify(1, 1, n, ops[i].l, ops[i].r, ops[i].k, 1);
		else {
			auto now = seg1.query(1, 1, n, ops[i].a);
			cnt++;
			if (now.second < ops[i].b) fin[cnt] = 1;
			else {
				ops[i].b += (now.first - now.second);
				qs[ops[i].a].push_back({ ops[i].b,cnt });
			}
		}
	}
	for (int i = 1; i <= n; i++) sort(qs[i].begin(), qs[i].end());
	seg2.build(1, 1, n);
	for (int i = 1; i <= q; i++)
		if (ops[i].t == 1) seg2.modify(1, 1, n, ops[i].l, ops[i].r, ops[i].k, ops[i].c);
	for (int i = 1; i <= cnt; i++) {
		if (fin[i]) cout << "0\n";
		else cout << ans[i] << '\n';
	}

	return 0;
}
```
