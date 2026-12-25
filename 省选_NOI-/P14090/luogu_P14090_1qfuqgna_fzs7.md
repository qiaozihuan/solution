给个两只老哥做法。

首先发现和长度无关，于是将 $A,B$ 离散化掉，把它放到值域上考虑，然后感觉 $k$ 不好处理，我们感受一下，$k$ 在越大的时候增加答案变化越小，遂使用 wqs 二分把它扔掉。

假设二分中点为 $mid$，我们的问题就变成了选一些标记点，获取与点有交区间个数的贡献，每选一个点付出 $mid$ 代价，求最多获取的贡献。

设 $f_i$ 表示考虑离散化后前 $i$ 个值，钦定 $i$ 必选为标记点，转移大概如下。

$$f_i = \max\limits_{j=1}^{i-1}{f_j+sum_{i,j}-mid}$$

其中 $sum_{i,j}$ 为与 $i$ 有交且与 $j$ 无交的区间个数。

线段树优化转移即可，惟一的难点在于动态维护 $sum_{i,j}$。

考虑扫到 $i$ 的时候维护所有 $sum_{i,j}$，对于一对 $A,B$（这里都是离散化后的值），会对所有的 $A \le i \le B$ 且 $j < i - 1$ 产生贡献，于是我们扫描线，当 $i=A$ 时线段树上给 $[1,A-1]$ 加上 $1$ 的贡献，当 $i=B+1$ 时线段树上再给贡献减掉就行了。

然后过程中顺便维护选的点数就做完了，总复杂度 $O(n \log^2 n)$

代码可能比较丑 qwq。

~~~cpp
#include <bits/stdc++.h>
using namespace std;

inline int read(void) {
	int x = 0, f = 1; char c = getchar();
	while (c > '9' || c < '0') {
		if (c == '-') f = -1;
		c = getchar();
	}
	while (c >= '0' && c <= '9') x = (x << 1) + (x << 3) + c - 48, c = getchar();
	return x * f;
}

int n, k, L, R, MID, ans, tag[100000], l[10005], r[10005], s[20005], cnt;
map<int, int> mp;
pair<int, int> tree[100000], f[20005];
vector<pair<int, int> > v[20005];

void clear (int x, int l, int r) {
	tag[x] = tree[x]. first = tree[x]. second = 0;
	if (l == r) return;
	int mid = l + r >> 1;
	clear(x << 1, l, mid), clear(x << 1 | 1, mid + 1, r);
}

pair<int, int> mxx (pair<int, int> x, pair<int, int> y) {
	if (x. first == y. first) return x. second < y. second ? x : y;
	return max(x, y);
}

void add (int x, int l, int r, int ql, int qr, int qk) {
	if (l == ql && r == qr) {
		tag[x] += qk;
		tree[x]. first += qk;
		return;
	}
	tag[x << 1] += tag[x], tag[x << 1 | 1] += tag[x], tree[x << 1]. first += tag[x], tree[x << 1 | 1]. first += tag[x], tag[x] = 0;
	int mid = l + r >> 1;
	if (qr <= mid) add(x << 1, l, mid, ql, qr, qk);
	else if (ql > mid) add(x << 1 | 1, mid + 1, r, ql, qr, qk);
	else add(x << 1, l, mid, ql, mid, qk), add(x << 1 | 1, mid + 1, r, mid + 1, qr, qk);
	tree[x] = mxx(tree[x << 1], tree[x << 1 | 1]);
}

void upd (int x, int l, int r, int qx, pair<int, int> qk) {
	if (l == r) {
		tree[x]. first += qk. first, tree[x]. second += qk. second;
		return;
	}
	tag[x << 1] += tag[x], tag[x << 1 | 1] += tag[x], tree[x << 1]. first += tag[x], tree[x << 1 | 1]. first += tag[x], tag[x] = 0;
	int mid = l + r >> 1;
	if (qx <= mid) upd(x << 1, l, mid, qx, qk);
	else upd(x << 1 | 1, mid + 1, r, qx, qk);
	tree[x] = mxx(tree[x << 1], tree[x << 1 | 1]);
}

pair<int, int> query (int x, int l, int r, int ql, int qr) {
	if (l == ql && r == qr) return tree[x];
	tag[x << 1] += tag[x], tag[x << 1 | 1] += tag[x], tree[x << 1]. first += tag[x], tree[x << 1 | 1]. first += tag[x], tag[x] = 0;
	int mid = l + r >> 1;
	if (qr <= mid) return query(x << 1, l, mid, ql, qr);
	else if (ql > mid) return query(x << 1 | 1, mid + 1, r, ql, qr);
	else return mxx(query(x << 1, l, mid, ql, mid), query(x << 1 | 1, mid + 1, r, mid + 1, qr));
}

pair<int, int> solve (int x) {
	clear(1, 0, cnt);
	pair<int, int> rtn = {0, 0};
	for (int i = 1; i <= cnt; i++) {
		for (auto [j, u] : v[i]) add(1, 0, cnt, 0, j, u);
		f[i] = query(1, 0, cnt, 0, i - 1);
		f[i]. first -= x, f[i]. second++;
		upd(1, 0, cnt, i, f[i]);
		rtn = mxx(rtn, f[i]);
	}
	return rtn;
}

int main(void) {
	n = read(), k = read();
	for (int i = 1; i <= n; i++) s[i] = l[i] = read(), s[i + n] = r[i] = read();
	sort(s + 1, s + 1 + 2 * n);
	for (int i = 1; i <= 2 * n; i++) if (!mp[s[i]]) mp[s[i]] = ++cnt;
	for (int i = 1; i <= n; i++) l[i] = mp[l[i]], r[i] = mp[r[i]], v[l[i]]. push_back({l[i] - 1, 1}), v[r[i] + 1]. push_back({l[i] - 1, -1});
	L = 0, R = n;
	while (L <= R) {
		MID = L + R >> 1;
		auto rtn = solve(MID);
		if (rtn. second <= k) R = MID - 1, ans = MID;
		else L = MID + 1;
	}
	auto rtn = solve(ans);
	printf("%d", min(n, rtn. first + ans * k));
	return 0;
}
~~~
