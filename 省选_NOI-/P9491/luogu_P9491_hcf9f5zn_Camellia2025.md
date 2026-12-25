考虑说把贡献拆开，思考每一个数，会被贡献几次。

具体的，对于你排完序后的 $S_{i, k}$ 已经有 $k - 1$ 个数比他小了，那么在另一个集合 $S_{j}$ 中第 $m - k + 1$ 个只有比它大，$S_{i, k}$ 才会被算一次。

那么就可以考虑说把排序后的 $S_i$ 的每一位分离出来看，建 $m$ 颗棵树状数组，算一个集合的所有贡献时候就枚举该集合的每一位。

当前枚举到第 $k$ 位，就在第 $m - k + 1$ 棵树状数组上查有多少个大于 $S_{i, k}$ 的，那么这一位就会被算这么多次。

但是还没有做完，这样我们只算了对于 $S_i$ 来说所做的贡献。

考虑我们在第 $m - k + 1$ 棵树状数组上查有多少个大于 $S_{i, k}$ 的时候，相对的，对于那些小于 $S_{i, k}$ 的数，他们应该在和 $S_i$ 做一次 $f$ 的时候也都被算一次贡献，这是**相对的**，于是再开一批树状数组记录权值和即可。

然后我还离散化了一下，不然开动态开点线段树貌似也行吧，不过我没试过。

### code

```
#include <iostream>
#include <algorithm>
#include <vector>

#define ll long long

#define eb emplace_back

using namespace std;

const int N = 1e4 + 5;
const int Q = 1e4 + 5;
const int M = 110;

int n, m, q; 

int b[M], pre[N + Q], lst[N];

int a[N + Q][M];

struct BIT {
	ll c[N + Q];
	
	void add (int x, ll k) {
		for (; x < N + Q; x += x & -x) c[x] += k;
	}
	
	ll sum (int x) {
		if (!x) return 0;
		ll res = 0;
		for (; x; x -= x & -x) res += c[x];
		return res;
	}
} bit[M], bit_[M];

vector <int> vec[M];

int s[N + Q];

int get (int j, int x) {
	return lower_bound (vec[j].begin (), vec[j].end (), x) - vec[j].begin () + 1;
}

int main () {
	ios :: sync_with_stdio (false), cin.tie (0), cout.tie (0);
	
	cin >> n >> m >> q;
	for (int i = 1; i <= n + q; ++ i) {
		if (i > n) {
			int id;
			cin >> id;
			pre[i] = lst[id];
			lst[id] = i;
		} else lst[i] = i;
		for (int j = 1; j <= m; ++ j) cin >> b[j];
		sort (b + 1, b + 1 + m);
		for (int j = 1; j <= m; ++ j) a[i][j] = b[j];
	}
	for (int j = 1; j <= m; ++ j) {
		int len = 0;
		for (int i = 1; i <= n + q; ++ i) s[++ len] = a[i][j];
		sort (s + 1, s + 1 + len), len = unique (s + 1, s + 1 + len) - s - 1; 
		for (int i = 1; i <= len; ++ i) vec[j].eb (s[i]);
	}
	ll ans = 0;
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j)
			ans += 1ll * a[i][j] * (i - 1 - bit[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1)) + 1ll * bit_[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1);
		for (int j = 1; j <= m; ++ j)	
			bit[j].add (get (j, a[i][j]), 1), bit_[j].add (get (j, a[i][j]), a[i][j]);
	}	
	cout << ans << '\n';
	for (int k = n + 1; k <= n + q; ++ k) {
		int i = pre[k];
		for (int j = 1; j <= m; ++ j)	
			bit[j].add (get (j, a[i][j]), -1), bit_[j].add (get (j, a[i][j]), -a[i][j]);
		for (int j = 1; j <= m; ++ j)
			ans -= 1ll * a[i][j] * (n - 1 - bit[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1)) + 1ll * bit_[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1);
		i = k;
		for (int j = 1; j <= m; ++ j)
			ans += 1ll * a[i][j] * (n - 1 - bit[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1)) + 1ll * bit_[m - j + 1].sum (get (m - j + 1, a[i][j]) - 1);
		for (int j = 1; j <= m; ++ j)	
			bit[j].add (get (j, a[i][j]), 1), bit_[j].add (get (j, a[i][j]), a[i][j]);
		cout << ans << '\n';
	}
	
	return 0;
}
```
