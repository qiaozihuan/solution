首先有一个很板子的动规，就是设 $dp_{i,j}$ 为第 $i$ 列，前 $i-1$ 列填满，第 $i$ 列格子被占的情况为 $j$ 的方案数。

$n \le 10^{18}$，所以需要用矩阵快速幂优化，由于有障碍，不能直接做，但是注意到只有有障碍所在列及其相邻列可能受影响，所以只用记录关键点来手动转移，其余直接矩乘做即可。

转移的时候，对于相邻两列（前列障碍状态 m1，后列障碍状态 m2），我们算出来一个 $4\times4$ 的表示转移方案数的矩阵（$k_{i,j}$ 表示从当前列覆盖状态 $i$ 转移到当前列覆盖完，下一列覆盖状态为 $j$ 的方案数）：

枚举前列覆盖状态 $i$（这里把障碍也算作被覆盖），分类讨论：

1. 若当前列未被覆盖的状态为 $0$，则不需要放，直接转移到下一列原始状态即可。
2. 若当前列空了 $1$ 格（状态为 $2$ 或 $3$），可以直接用一格的砖填满，也可以用一个 L 形状的砖填满。
3. 若当前列全空，则可以用 $2$ 个一格的砖填了，也可以用 L 形砖块填满，这里有用 B 或 D 砖块填两种选择。如果下一列也是全空的，就可以用一个 L 形砖加上一个一格的砖填，这里也有两种选择。

函数的实现：

```cpp
Mt get(int m1, int m2) {
	Mt k;
	for (int i = 0; i < 4; i++) {
		if ((i & m1) != m1) continue;//障碍已覆盖
		int st = (~i) & 3;//未覆盖的状态
		if (!st) k.mat[i][m2]++;
		else if (st != 3) {
			k.mat[i][m2]++;
			if (!(m2 & 3)) k.mat[i][3]++;
		} else {
			k.mat[i][m2]++;
			if (!(m2 & 1)) k.mat[i][m2 | 1]++;
			if (!(m2 & 2)) k.mat[i][m2 | 2]++;
			if (!(m2 & 3)) k.mat[i][m2 | 3] += 2;
		}
	}
	return k;
}
```

现在考虑整体转移，把每个障碍的前一列，后一列和当前列当成关键点记录下，排序去重，然后对于每两个关键点分情况转移（这里记 $b_i$ 为当前关键点所在列，$b_{i+1}$ 为下一个关键点所在列）：

1. 若两个关键点挨在一起，直接从 $b_i$ 转移到 $b_{i+1}$ 即可。

2. 没挨在一起的情况就先从 $b_i$ 转移到 $b_{i}+1$，再做一个指数为 $b_{i+1}-b_i-2$ 的矩阵快速幂从 $b_i+2$ 推到 $b_{i+1}$，最后从 $b_{i+1}-1$ 转移到 $b_{i+1}$ 即可。至于为什么要分开是因为中间不受障碍影响，但边上两列要受影响。

最后再统计第 $n$ 列合法状态的方案数即可，之所以不能只看填满了的状态是因为 $dp_{n}$ 并没有考虑填满第 $n$ 列的方案数，但是填满的状态一定可以通过填若干个一个的砖块来补成满的。

代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned ll
#define Suika 0
using namespace std;
const ll mod = 1e9 + 7;
const int N = 6e6 + 10, M = 30;
struct Mt {
	ll mat[4][4];
	Mt() { memset(mat, 0, sizeof mat); };
	Mt operator * (Mt t) const {
		Mt res;
		for (int i = 0; i < 4; i++) {
			for (int k = 0; k < 4; k++) {
				for (int j = 0; j < 4; j++) {
					res.mat[i][j] = (res.mat[i][j] + mat[i][k] * t.mat[k][j]) % mod;
				}
			}
		}
		return res;
	}
};
vector<ll> mul(vector<ll> vec, Mt m) {//在矩阵上做转移，vec 是当前列 dp 数组，m 是存转移方案数的矩阵。
	vector<ll> res(4, 0);
	for (int i = 0; i < 4; i++) {
		for (int j = 0; j < 4; j++) res[j] = (res[j] + vec[i] * m.mat[i][j]) % mod;
	}
	return res;
}
Mt qpow(Mt x, ll y) {
	Mt res;
	for (int i = 0; i < 4; i++) res.mat[i][i] = 1;
	while (y) {
		if (y & 1) res = res * x;
		x = x * x;
		y >>= 1;
	}
	return res;
}
Mt get(int m1, int m2) {
	Mt k;
	for (int i = 0; i < 4; i++) {
		if ((i & m1) != m1) continue;
		int st = (~i) & 3;
		if (!st) k.mat[i][m2]++;
		else if (st != 3) {
			k.mat[i][m2]++;
			if (!(m2 & 3)) k.mat[i][3]++;
		} else {
			k.mat[i][m2]++;
			if (!(m2 & 1)) k.mat[i][m2 | 1]++;
			if (!(m2 & 2)) k.mat[i][m2 | 2]++;
			if (!(m2 & 3)) k.mat[i][m2 | 3] += 2;
		}
	}
	return k;
}
#define pb push_back
ll n, m, x, y, ans;
map<ll, ll> mp;
ll b[N];
int tot;
vector<ll> dp(4);
int main() {
	ios::sync_with_stdio(Suika);
	cin.tie(Suika);cout.tie(Suika);
	cin >> n >> m;
	for (int i = 1; i <= m; i++) {
		cin >> x >> y;
		mp[y] |= (1ll << x - 1);
	}
	b[1] = 1, b[2] = n, tot = 2;
	for (auto it : mp) {
		b[++tot] = it.first;
		if (it.first != 1) b[++tot] = it.first - 1;
		if (it.first != n) b[++tot] = it.first + 1;
	}
	sort(b + 1, b + tot + 1);
	tot = unique(b + 1, b + tot + 1) - b - 1;
	dp[mp[1]] = 1;
	for (int i = 1; i < tot; i++) {
		if (b[i] + 1 == b[i + 1]) {
			dp = mul(dp, get(mp[b[i]], mp[b[i + 1]]));//都有障碍
		} else {
			dp = mul(dp, get(mp[b[i]], 0));//b[i] ~ b[i] + 1，前有障碍，后无障碍
			if (b[i + 1] > b[i] + 2) dp = mul(dp, qpow(get(0, 0), b[i + 1] - b[i] - 2));//b[i] + 2 ~ b[i + 1]，无障碍，用 get(0, 0) 当转移矩阵
			dp = mul(dp, get(0, mp[b[i + 1]]));//b[i + 1] - 1 ~ b[i + 1]，前无障碍，后有障碍
		}
	}
	for (int i = 0; i < 4; i++) if ((i & mp[n]) == mp[n]) ans = (ans + dp[i]) %  mod;//要覆盖最后一行的障碍
	cout << ans;
	return Suika;
}
```

这里在存关键点的时候直接把 $1$ 和 $n$ 存进去会方便些。
