先把不下降子序列用离散化转成上升子序列。

观察一个怎么样的删除顺序可以满足最后剩下一个上升子序列，且中途不会因为已经满足条件而停止。

我们钦定的这个上升子序列可能并没有完全拓展，如果最后一次删除的时候删掉的这个元素可以继续拓展的话，那么我们会直接停止，并不会拓展到我们钦定的这个子序列。

所以我们最后一次删掉的元素不能和这个序列继续拓展，而当存在一个这样的元素时，前面的每一个时刻都不可能成为一个上升子序列。

那么我们就得到了一个结论。当这个上升子序列外的数总个数为 $p$，共有 $q$ 个仍然能和子序列内的拓展时，答案为 $C_{p-1}^q\times q! \times (p-q)!$。拆组合数，化为 $\frac{(p-1)!}{q!(p-q-1)!}\times q! \times (p-q)!=(p-1)!\times (p-q)$。

对于 $(p-1)! \times p=p!$ 我们可以使用树状数组优化 dp 求出每一种长度的上升子序列的个数。而对于后半部分，我们可以先求长度为 $p+1$ 的上升子序列个数，再枚举删除掉的哪一个元素，就得到了 $\sum q$，也就得到答案。

时间复杂度 $O(n^2\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int  n, m, a[2005], jie[2005], g[2005][2005], ans, ls[2005];
map<int, int> ma;
const long long mod = 1000000007;
struct SZSZ {
	int t[2005];
	inline int lowbit(int p) {
		return p & -p;
	}
	inline void add(int p, int q) {
		while (p <= n+2) {
			t[p] = (t[p] + q) % mod;
			p += lowbit(p);
		}
	}
	inline int query(int p) {
		int cnt = 0;
		while (p) {
			cnt = (cnt + t[p]) % mod;
			p -= lowbit(p);
		}
		return cnt;
	}
} t[2005];
signed main() {
//	freopen("delete.in", "r", stdin);
//	freopen("delete.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	jie[0] = 1;
	for (int i = 1; i <= 2000; i++) {
		jie[i] = jie[i - 1] * 1ll * i % mod;
	}
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		ls[i] = a[i];
	}
	sort(ls + 1, ls + n + 1);
	for (int i = n; i >= 1; i--) ma[ls[i]] = i;
	for (int i = 1; i <= n; i++) {
		a[i] = ma[a[i]]++;
	}
	a[0] = 0;
	g[0][0] = 1;
	t[0].add(1, 1);
	a[n + 1] = n + 1;
	for (int i = 1; i <= n + 1; i++) {
		for (int j = 1; j <= i; j++) {
			g[i][j] = t[j - 1].query(a[i]);
			t[j].add(a[i] + 1, g[i][j]);
		}
	}
	for (int i = 2; i <= n; i++) {
		ans = (ans + jie[n - i] * 1ll * (((n - i + 1) * 1ll * g[n + 1][i] % mod - i * 1ll * g[n + 1][i + 1] % mod + mod) % mod) % mod) % mod;
	}
	if (g[n + 1][n + 1] != 0) ans = (ans + 1) % mod;
	cout << ans;
}
