如果已经确定了选的蛋糕的集合 $S$，那么一定是将 $S$ 中的蛋糕按照 $C$ 从小到大排序最优，即：
$$
\text{val}(S)=\sum\limits_{i\in S}V_i-2\left(\max\limits_{i\in S}\{C_i\}-\min\limits_{i\in S}\{C_i\}\right)
$$
因此将蛋糕按 $C$ 从小到大排序，钦定左右端点 $l$ 和 $r$ 后，剩下的 $m-2$ 个蛋糕一定取的是 $[l+1,r-1]$ 中 $V_i$ 前 $m-2$ 大的，那么设 $f_i$ 表示右端点为 $i$ 的最大值，有：
$$
f_i=\max_{1\le j\le i-m+1}\{V_i+V_j+\text{sumk}(j+1,i-1,m-2)-2(C_i-C_j)\}
$$
其中 $\text{sumk}(l,r,k)$ 表示 $[l,r]$ 内前 $k$ 大的 $V_i$ 之和，可以使用主席树做到单次 $\mathcal O(\log n)$ 查询。

仍然不太好做，但发现一个事实：没有必要去管“必须选 $l$ 和 $r$”的限制，因为如果选的集合 $S\subseteq[l,r]$ 但不包含 $l$ 和 $r$，那么在真实的区间 $[l',r']\subseteq[l,r]$ 处统计一定不劣于在 $[l,r]$ 处统计。

因此只需要选择 $[l,r]$ 内前 $m$ 大的 $V_i$ 即可，新的 $f$ 的计算式：
$$
\begin{aligned}
f_i&=\max_{1\le j\le i-m+1}\{\text{sumk}(j,i,m)-2(C_i-C_j)\}\\
&=\max_{1\le j\le i-m+1}\{\text{sumk}(j,i,m)+2C_j\}-2C_i
\end{aligned}
$$
设 $w(j,i)=\text{sumk}(j,i,m)+2C_j$，可以发现 $w$ 满足四边形不等式。

> 证明：要证对于 $a\le b\le c\le d$，有 $w(a,c)+w(b,d)\ge w(a,d)+w(b,c)$，两边同时减去 $2(C_c+C_d)$ 并移项得：
> $$
> \text{sumk}(a,d,m)-\text{sumk}(a,c,m)\le\text{sumk}(b,d,m)-\text{sumk}(b,c,m)
> $$
> 这是显然的：从 $[a,c]$ 扩展到 $[a,d]$，能替换的数一定是从 $[b,c]$ 扩展到 $[b,d]$ 的子集。

因此 $f$ 具有决策单调性，分治即可，时间复杂度为 $\mathcal O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5; const ll INF = 1e18;
int n, m, tot, cnt, num[N], rt[N], val[N]; ll f[N];
struct cake { int v, c; } a[N];
struct node { int cnt, lc, rc; ll sum; } t[N * 20];
void upd(int &p, int q, int l, int r, int x, int v) {
	t[p = ++tot] = t[q], t[p].cnt++, t[p].sum += v;
	if (l == r) return val[l] = v, void(); int mid = l + r >> 1;
	x <= mid ? upd(t[p].lc, t[q].lc, l, mid, x, v) : upd(t[p].rc, t[q].rc, mid + 1, r, x, v);
}
ll qry(int p, int q, int l, int r, int k) {
	if (t[q].cnt - t[p].cnt <= k) return t[q].sum - t[p].sum;
	if (l == r) return k * val[l]; int mid = l + r >> 1;
	if (k <= t[t[q].rc].cnt - t[t[p].rc].cnt) return qry(t[p].rc, t[q].rc, mid + 1, r, k);
	return t[t[q].rc].sum - t[t[p].rc].sum + qry(t[p].lc, t[q].lc, l, mid, k - t[t[q].rc].cnt + t[t[p].rc].cnt);
}
ll w(int l, int r) { return a[l].v + a[r].v + qry(rt[l], rt[r - 1], 1, cnt, m - 2) - (a[r].c - a[l].c << 1); }
void solve(int l, int r, int pl, int pr) {
	if (l > r || pl > pr) return; int mid = l + r >> 1, ps = pl; ll t;
	for (int i = pl, up = min(pr, mid - m + 1); i <= up; i++) if ((t = w(i, mid)) > f[mid]) f[mid] = t, ps = i;
	solve(l, mid - 1, pl, ps), solve(mid + 1, r, ps, pr);
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m, fill(f + 1, f + 1 + n, -INF);
	for (int i = 1; i <= n; i++) cin >> a[i].v >> a[i].c, num[++cnt] = a[i].v;
	sort(a + 1, a + 1 + n, [](cake a, cake b) { return a.c < b.c; });
	sort(num + 1, num + 1 + cnt), cnt = unique(num + 1, num + 1 + cnt) - num - 1;
	for (int i = 1; i <= n; i++) upd(rt[i], rt[i - 1], 1, cnt, lower_bound(num + 1, num + 1 + cnt, a[i].v) - num, a[i].v);
	solve(1, n, 1, n); ll ans = -INF;
	for (int i = 1; i <= n; i++) ans = max(ans, f[i]); cout << ans;
}
```
