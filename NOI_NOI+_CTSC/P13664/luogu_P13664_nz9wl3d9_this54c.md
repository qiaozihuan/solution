真服了，模拟赛瞪出做法了，卡常卡了两个小时被卡成啥子了。

首先依旧是发现了一些神秘性质。如果不是删完了所有行，那么删行一定不减少列的数量。所以我们发现当我们钦定所有列都要删掉的时候，中间穿插删列等价于加入一个数，然后原先列的答案变的更不大，容易发现这堆数的最小值不可能变大。同理，钦定所有行都删的时候删列也不会变优秀。

然后，本题转化为多次询问子矩阵内所有行的 mex 的 min。考虑 $m=1$ 的弱化版做法是离线扫描线，只能做到线性对数级别。于是我们顺着这个思路思考，扫描线后询问的本质是对值域二分，查看一下这个值域的所有数是否都在区间内部。扩展到二维实际等价于多一个维度，然后发现做完了。

具体方法是，对多次询问整体二分，每次二分内部把 $[l,mid]$ 的值域内全部加入集合，然后扫描线询问的列，每次加入一个点等价于单点修改一个行上某个颜色的最后位置，然后更改的新值查询这个行上所有颜色最后位置的最小值，这部分可以用堆维护。询问时等价于查询区间最小值，加上前面的单点修改可以用线段树维护。

总时间复杂度 $O(n\log^2n)$，可以用线段树套主席树做到强制在线，但是时空常数都太大。

注：本题卡常极其严重，推荐实现时预处理每个点上一个同行同值的位置，以及将线段树换成非递归配合快读食用。

附上卡常前代码。

```cpp
#include <bits/stdc++.h>
#include <unordered_map>
#define N 300010
#define ls nw << 1
#define rs nw << 1 | 1
using namespace std;
vector<pair<int, int>> pos[N];
set<pair<pair<int, int>, int>> st;
multiset<int> val[N];
unordered_map<int, int> mp[N];
int n, m, k;
int v, len;
struct qry { int l, u, r, d, ps; }q[N], q1[N], q2[N];
int seg[N << 2];
int ans[N];
inline void modify(int nw, int l, int r, int p)
{
	if (l == r) return (void)(seg[nw] = (val[p].size() < len ? 0 : *val[p].begin()));
	int mid = (l + r) >> 1;
	if (p <= mid) modify(ls, l, mid, p);
	else modify(rs, mid + 1, r, p);
	seg[nw] = min(seg[ls], seg[rs]);
}
inline int query(int nw, int l, int r, int pl, int pr)
{
	if (pl <= l && r <= pr) return seg[nw];
	int mid = (l + r) >> 1, res = 1e9;
	if (pl <= mid) res = min(res, query(ls, l, mid, pl, pr));
	if (mid < pr) res = min(res, query(rs, mid + 1, r, pl, pr));
	return res;
}
void bs(int l, int r, int ql, int qr)
{
	if (ql > qr) return;
	if (l == r)
	{
		for (int i = ql; i <= qr; i++) ans[q[i].ps] = max(ans[q[i].ps], l);
		return;
	}
	int mid = (l + r) >> 1, cnt1 = 0, cnt2 = 0; len = mid - l + 1;
	for (int i = l; i <= mid; i++)
		for (int j = 0; j < pos[i].size(); j++)
			st.emplace(pos[i][j], i);
	auto it = st.begin();
	for (int i = ql; i <= qr; i++)
	{
		while (it != st.end() && it->first.first <= q[i].r)
		{
			int ps = it->first.second;
			if (mp[ps].find(it->second) != mp[ps].end()) val[ps].erase(val[ps].find(mp[ps][it->second]));
			mp[ps][it->second] = it->first.first, val[ps].insert(it->first.first);
			modify(1, 1, 3e5, ps), it++;
		}
		if (query(1, 1, 3e5, q[i].u, q[i].d) >= q[i].l) q2[cnt2++] = q[i];
		else q1[cnt1++] = q[i];
	}
	for (pair<pair<int, int>, int> p : st)
	{
		int ps = p.first.second;
		mp[ps].clear(); val[ps].clear();
		modify(1, 1, 3e5, ps);
	}
	st.clear();
	for (int i = 0; i < cnt1; i++) q[ql + i] = q1[i];
	for (int i = 0; i < cnt2; i++) q[ql + cnt1 + i] = q2[i];
	bs(l, mid, ql, ql + cnt1 - 1);
	bs(mid + 1, r, ql + cnt1, qr);
}
int main()
{
	cin >> n >> m >> k;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			if (cin >> v, v < 3e5)
				pos[v].emplace_back(i, j);
	for (int i = 1; i <= k; i++) cin >> q[i].l >> q[i].u >> q[i].r >> q[i].d, q[i].ps = i;
	sort(q + 1, q + 1 + k, [](qry a, qry b)->bool {return a.r < b.r; });
	bs(0, 3e5, 1, k);
	for (int i = 0; i < 3e5; i++)
		for (pair<int, int>& p : pos[i])
			swap(p.first, p.second);
	for (int i = 1; i <= k; i++) swap(q[i].l, q[i].u), swap(q[i].r, q[i].d);
	sort(q + 1, q + 1 + k, [](qry a, qry b)->bool {return a.r < b.r; });
	bs(0, 3e5, 1, k);
	for (int i = 1; i <= k; i++) cout << ans[i] << '\n';
	return 0;
}
```
