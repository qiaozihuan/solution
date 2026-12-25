### [P15810 [JOI 2013 Final] 冒泡排序](https://www.luogu.com.cn/problem/P15810)
一种没脑子的不优做法。显然只交换 $a_l \gt a_r$ 的数对。考虑交换 $(l,r)$ 产生的贡献是一个矩形状物，即 $\sum \limits _ {k = l +1}^{r - 1} [a_l \ge a_k \gt a_r] + \sum \limits _{k = l+1}^{r-1}[a_l \gt a_k \ge a_r] + 1$。对于 $(l,r)$ 如果存在 $l'$ 使得 $l' \le l$ 且 $a_{l'} \gt a_l$，那么用 $l \gets l'$ 一定更优，同理对 $r$。可知 $l$ 是前缀最大值，$r$ 为后缀最小值。把这些特定的位置抽出来。我们设对于一个 $l$ 所对应的贡献最大的**最小**的 $r$ 为 $p_r$。若 $a_l \le a_r$，则贡献记为 $0$。反证可知有决策单调性。那么写决策单调性分治即可，由于用莫队计算贡献，复杂度 $\mathcal O(n \log^2 n)$。可过。注意特判数列单增情况。
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10;
using ll = long long;

vector<int> nums;
int n, m, k, w[N];
int L[N], R[N];
int c[N], res;

void add(int x, int y) {
	while (x <= n) c[x] += y, x += (x & -x);
}
int qry(int x) {
	int res = 0;
	while (x) res += c[x], x -= (x & -x);
	return res;
}
int ql = 1, qr = 0;
int query(int l, int r) {
	while (ql > l) add(w[ -- ql], 1);
	while (qr < r) add(w[ ++ qr], 1);
	while (ql < l) add(w[ql ++ ], -1);
	while (qr > r) add(w[qr -- ], -1);
	return max(0, qry(w[ql] - 1) - qry(w[qr] - 1) - 1 + qry(w[ql]) - qry(w[qr]));
}
void solve(int l, int r, int pl, int pr) {
	if (l > r || pl > pr) return ;
	int mid = l + r >> 1, p = -1, ans = -1;
	for (int i = pl, d; i <= pr; i ++ ) {
		if (L[mid] >= R[i]) continue ;
		if ((d = query(L[mid], R[i])) > ans) {
			res = max(res, d), ans = d, p = i;
		}
	}
	if (p == -1) solve(l, mid - 1, pl, pr);
	else solve(l, mid - 1, pl, p), solve(mid + 1, r, p, pr);
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n; for (int i = 1; i <= n; i ++ ) cin >> w[i], nums.push_back(w[i]);
	sort(nums.begin(), nums.end()); nums.erase(unique(nums.begin(), nums.end()), nums.end());
	for (int i = 1; i <= n; i ++ ) w[i] = lower_bound(nums.begin(), nums.end(), w[i]) - nums.begin() + 1;
	ll tot = 0; bool flg = 1;
	for (int i = 1; i < n; i ++ ) if (w[i] >= w[i + 1]) flg = 0;
	if (flg) return puts("1"), 0;
	for (int i = n; i; i -- ) {
		tot += qry(w[i] - 1);
		add(w[i], 1);
	} memset(c, 0, sizeof c);
	int lst = 0;
	for (int i = 1; i <= n; i ++ ) {
		if (w[i] > lst) L[ ++ m] = i;
		lst = max(lst, w[i]);
	} lst = n + 1;
	for (int i = n; i; i -- ) {
		if (w[i] < lst) R[ ++ k] = i;
		lst = min(lst, w[i]);
	} reverse(R + 1, R + 1 + k);
	solve(1, m, 1, k);
	cout << min(tot, tot - res) << '\n';
	return 0;
} 
```
