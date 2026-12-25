我们注意到，时间限制 $25$ 秒，空间限制可以让你开 $10^9$ 个整数。所以我们可以乱搞。

首先，转换一下题面，相当于给定一个 $a$ 和一个初始全部为 $0$ 的 $v$。修改操作是对 $v$ 数组的前缀执行区间加，查询操作是 $\sum\limits_{i=1}^{p_j}[a_i \ge d_j]w_i$。

首先想到：分块处理。如果是整块全部加，可以预处理一个 $c$ 数组，$c_i$ 代表有多少个在块内的 $a_j$，使 $a_j \ge i$。用一个变量 $sum$ 维护整块加了多少。在求解答案时，只需要把散块加减的贡献加上 $sum \times c_{d_j}$。

对于散块的加减，相当于对于不超过块长个数，执行单点加。查询贡献时，相当于查询后缀和。上面两个操作可以使用树状数组或其他数据结构实现，但是这样会多带一个 $\log$ 在复杂度内，就会 TLE 到飞起。

思考如何优化，发现每一次操作，不同单点加的位置的数量不会超过块长个。我们把这个东西离散化一下，然后每一次暴力前缀和维护，可以把修改优化掉一个 $\log$。但是查询时需要一个二分，要优化掉这个 $\log$，可以把每一个块中每一个点二分的结果预处理出来，空间换时间。

由于块的数量太多会 MLE，所以把块长开大一点，可以通过。

## AC CODE：

```
#include <bits/stdc++.h>
typedef long long ll;
typedef double lf;
typedef long double ld;
using namespace std;
const int N = 1000000, L = 4000;
int n, m, z, a[N + 100], b[N + 100];
struct node{
	int val, idx;
} temp[N + 100];
int idx[N + 100];
ll temp1[L + 10];
bool cmp(node a, node b) {
	return a.val < b.val;
}
ll sum[N / L + 10][L + 10], sum1[N / L + 10];
int cov[N / L + 10][N + 100];
int lb[N / L + 10][N + 100];
ll v[N];
// 第 i 个块，左端点为 i * L, 右端点为 (i + 1) * L - 1
ll getsum(int idx, int i) {
	int l = max(1, idx * L);
	int idx1 = lb[idx][i];
	if (!idx1) return sum[idx][L];
	return sum[idx][L] - sum[idx][idx1 - 1];
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m >> z;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	for (int i = 0; i * L <= n; i++) {
		int l = max(i * L, 1), r = min((i + 1) * L - 1, n);
		for (int j = l; j <= r; j++) {
			temp[j].val = a[j], temp[j].idx = j;
		}
		sort(temp + l, temp + r + 1, cmp);
		for (int j = l; j <= r; j++) {
			b[j] = temp[j].val;
			idx[temp[j].idx] = j;
			cov[i][1]++, cov[i][a[j] + 1]--;
		}
		int pt = l;
		for (int j = 0; j <= N; j++) {
			while (pt <= r && b[pt] < j) pt++;
			lb[i][j] = pt - l;
			if (j) cov[i][j] += cov[i][j - 1];
		}
	}
	int q = m + z;
	while (q--) {
		int op, p, w;
		cin >> op >> p >> w;
		if (op == 1) {
			for (int i = 0; i * L <= p; i++) {
				if ((i + 1) * L - 1 <= p) {
					sum1[i] += w;
				}
				else {
					for (int j = max(1, i * L); j <= p; j++) {
						temp1[idx[j] - max(1, i * L)] += w;
						v[j] += w;
					}
					ll q = 0;
					for (int j = 0; j <= L; j++) {
						q += temp1[j];
						temp1[j] = 0;
						sum[i][j] += q;
					}
				}
			}
		}
		else {
			ll ans = 0;
			for (int i = 0; i * L <= p; i++) {
				if ((i + 1) * L - 1 <= p) {
					ans += getsum(i, w) + sum1[i] * cov[i][w];
				}
				else {
					for (int j = max(1, i * L); j <= p; j++) {
						if (a[j] >= w) {
							ans += v[j] + sum1[i];
						}
					}
				}
			}
			cout << ans << '\n';
		}
	}
	return 0;
}
```
