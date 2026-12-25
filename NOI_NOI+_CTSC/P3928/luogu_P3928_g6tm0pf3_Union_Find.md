首先看到题目，考虑 dp。

一开始我设 $f_{i,0/1/2}$ 表示第 $i$ 位选了第 $j+1$ 行的答案，但发现无法处理选第 $3$ 行的情况，所以改成 $f_{i,0/1/2/3}$ 分别表示第 $i$ 位选了第 $1$ 行，第 $2$ 行以及选了第 $3$ 行，是单调增和降的情况。

考虑转移。$f_{i,0} = \max_{j<i \wedge a_{1,j} \leq a_{1,i},1 \leq k \leq 4}(f_{j,k}+1)$ 和 $f_{i,1} = \max_{j<i \wedge a_{2,j} \geq a_{2,i},1 \leq k \leq 4}(f_{j,k}+1)$ 应该是最简单的了。

最后两种情况，$f_{i,2} = \max_{j<i \wedge a_{3,j} \leq a_{3,i},k = 0,1,2}(f_{j,k}+1)$ 和 $f_{i,3} = \max_{j<i \wedge a_{3,j} \geq a_{3,i},k=0,1,3}(f_{j,k}+1)$。

暴力转移是 $O(n^2)$ 的，用线段树维护一下可以优化成 $O(n\log n)$ 的，注意离散化，而且 $a_i$ 会小于 $0$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
#define M 300000
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
ll n = rd(), a[4][N], f[N][4], tr[N << 4], ls[N << 4], rs[N << 4], rt[4], ans, ep, nls[N << 2], cnt;
void add(ll &p, ll l, ll r, ll x, ll k){
	if (!p) p = ++ep;
	if (l == r) return tr[p] = max(tr[p], k), void(0);
	ll mid = (l + r) >> 1;
	if (x <= mid) add(ls[p], l, mid, x, k);
	else add(rs[p], mid + 1, r, x, k);
	tr[p] = max(tr[ls[p]], tr[rs[p]]);
}ll ask(ll p, ll l, ll r, ll nl, ll nr){
	if (!p) return 0;
	if (nl <= l && r <= nr) return tr[p];
	ll mid = (l + r) >> 1, ans = 0;
	if (nl <= mid) ans = max(ans, ask(ls[p], l, mid, nl, nr));
	if (nr > mid) ans = max(ans, ask(rs[p], mid + 1, r, nl, nr));
	return ans;
}
int main(){
	for (int i = 1; i <= 3; i++) for (int j = 1; j <= n; j++) a[i][j] = rd(), nls[++cnt] = a[i][j];
	sort (nls + 1, nls + cnt + 1);
	cnt = unique(nls + 1, nls + cnt + 1) - nls - 1;
	for (int i = 1; i <= 3; i++) for (int j = 1; j <= n; j++) a[i][j] = lower_bound(nls + 1, nls + cnt + 1, a[i][j]) - nls - 1; 
	for (int i = 1; i <= n; i++){
		for (int k = 0; k < 4; k++) f[i][0] = max(f[i][0], ask(rt[k], 1, M, 1, a[1][i]) + 1);
		for (int k = 0; k < 4; k++) f[i][1] = max(f[i][1], ask(rt[k], 1, M, a[2][i], M) + 1);
		for (int k = 0; k < 4; k++) if (k != 3) f[i][2] = max(f[i][2], ask(rt[k], 1, M, 1, a[3][i]) + 1);
		for (int k = 0; k < 4; k++) if (k != 2) f[i][3] = max(f[i][3], ask(rt[k], 1, M, a[3][i], M) + 1);
		for (int k = 0; k < 4; k++) add(rt[k], 1, M, a[min(k + 1, 3)][i], f[i][k]), ans = max(ans, f[i][k]);//, cout << f[i][k] << " ";puts("");
	}printf ("%lld\n", ans);
	return 0;
}

```
