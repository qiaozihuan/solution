NOIP 模拟赛 T3。一个比较神仙的题吧。

首先，我们思考一下这个问题的弱化版：单组询问 $l=1,r=n$ 的答案，要求复杂度 $O(n\log n\log V)$。

考虑类 CDQ 分治状物，每一次计算左边和右边的区间数，然后统计跨过中点的区间。我们可以预处理出左边的后缀 $\gcd$，右边的前缀 $\gcd$，然后双指针合并一下。

具体的，我们从左区间的最左边开始考虑，那么可以与其配对的肯定是右区间的最左边，因为左区间的最左边是最大的，而右区间的最左边是最小的。接着我们不断的把左区间的右移，来让右区间的 $\gcd$ 变大，直到与左区间 $\gcd$ 之和不为 $0$ 为止，然后统计答案，左边这一个点所可以配对的右边的点就是右区间移动的步数个点。

那么现在已经有一个对于单组询问足够优秀的算法了，然后考虑怎么动态维护这个东西。一种简单的想法是看到区间查询和单点修改一个信息，就直接拍上线段树。

但是这样对于单层的合并是 $O(n\log V)$ 的，显然不够优秀。所以，我们需要优化。

考虑有哪些信息是有用的。当 $\gcd$ 有一段都是相同的时候，是可以统一做处理的，所以我们可以把前后缀 $\gcd$ 相同的段全部缩到一起去。这样处理之后，我们发现一个很好的性质：前后缀 $\gcd$ 只有 $O(\log n)$ 种不同的值，因为一次减小至少会使答案减半。

于是我们在每一个线段树节点上维护其前缀 $\gcd$ 和后缀 $\gcd$ 的不同连续段，以及区间中 $\gcd$ 不为 $0$ 的段数。然后就可以直接维护了，代码细节比较多。

建议大家写的好看一点，方便调试。

```cpp
#include <bits/stdc++.h>
#define rc(x) (x << 1 | 1)
#define lc(x) (x << 1)
#define int long long
#define endl '\n'
using namespace std;

int gcd(int a, int b) {
	if(a == b) return a;
	int az = __builtin_ctz(a), bz = __builtin_ctz(b), z = min(az, bz);
	b >>= bz;
	while(a) {
		a >>= az;
		int d = a - b;
		az = __builtin_ctz(d);
		b = min(a, b), a = abs(d);
	}
	return b << z;
}

const int N = 1e5 + 5;
using PII = pair<int, int>;
int n, a[N], q;
struct Node {
	vector<PII> pre, suf;
	/* 第一个值存储元素值，第二个存储长度 */ 
	int cnt;
	Node() : cnt(0) {}
	Node(int x) {
		cnt = (x == 1 ? 0 : 1);
		pre.push_back(make_pair(x, 1));
		suf.push_back(make_pair(x, 1));
	}
} t[N << 2];

/* 合并前缀 gcd */ 
vector<PII> merge_pre(vector<PII> lv, vector<PII> rv) {
	if(lv.empty()) return rv;
	if(rv.empty()) return lv;
	vector<PII> ans = lv;
	rv.begin() -> first = gcd(rv.begin() -> first, lv.back().first);
	for(int i = 1; i < rv.size(); i ++ ) rv[i].first = gcd(rv[i].first, rv[i - 1].first);
	int su = 0;
	for(int i = 0; i < rv.size() - 1; i ++ ) {
		su += rv[i].second;
		if(rv[i].first != rv[i + 1].first) {
			if(ans.back().first == rv[i].first) ans.back().second += su;
			else ans.push_back(make_pair(rv[i].first, su));
			su = 0;
		}
	}
	ans.push_back(make_pair(rv.back().first, su + rv.back().second));
	return ans;
}


/* 利用对称性合并后缀 gcd */ 
vector<PII> merge_suf(vector<PII> lv, vector<PII> rv) {
	reverse(lv.begin(), lv.end());
	reverse(rv.begin(), rv.end());
	vector<PII> ans = merge_pre(rv, lv);
	reverse(ans.begin(), ans.end());
	return ans;
}

/* 跨区间贡献，双指针一下 */
int calc(vector<PII> ls, vector<PII> rp) {
	if(ls.empty() || rp.empty()) return 0;
	int rptr = 0, rlen = rp[0].second, ans = 0;
	for(int i = 0; i < ls.size(); i ++ ) {
		while(rptr < rp.size() - 1 && gcd(ls[i].first, rp[rptr + 1].first) != 1) {
			rptr ++ ;
			rlen += rp[rptr].second;
		}
		if(gcd(ls[i].first, rp[rptr].first) != 1) ans += ls[i].second * rlen;
	}
	return ans;
}

Node merge(Node ld, Node rd) {
	Node ans;
	ans.pre = merge_pre(ld.pre, rd.pre);
	ans.suf = merge_suf(ld.suf, rd.suf);
	ans.cnt = ld.cnt + rd.cnt + calc(ld.suf, rd.pre);
	return ans;
}

/* 线段树 */ 
void pushup(int x) { t[x] = merge(t[lc(x)], t[rc(x)]); }
void build(int l, int r, int x) {
	if(l == r) {
		t[x] = Node(a[l]);
		return;
	}
	build(l, l + r >> 1, lc(x));
	build((l + r >> 1) + 1, r, rc(x));
	pushup(x);
}

void update(int l, int r, int x, int pos, int v) {
	if(l == r) {
		t[x] = Node(v);
		return;
	}
	int mid = l + r >> 1;
	if(pos <= mid) update(l, mid, lc(x), pos, v);
	else update(mid + 1, r, rc(x), pos, v);
	pushup(x);
}

Node query(int l, int r, int x, int ql, int qr) {
	if(ql <= l && r <= qr) return t[x];
	if(l > qr || ql > r) return Node();
	return merge(query(l, l + r >> 1, lc(x), ql, qr),
		query((l + r >> 1) + 1, r, rc(x), ql, qr));
} 

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for(int i = 1; i <= n; i ++ ) cin >> a[i];
	build(1, n, 1);
	for(int i = 1; i <= q; i ++ ) {
		int op, x, v;
		cin >> op >> x >> v;
		if(op == 1) update(1, n, 1, x, v);
		else cout << query(1, n, 1, x, v).cnt << endl;
	}
	return 0;
}
```
