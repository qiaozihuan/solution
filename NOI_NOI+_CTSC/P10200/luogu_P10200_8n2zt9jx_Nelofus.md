没想到我学的字符串在这里用上了。

根据一个经典结论，如果有三个串 $A,B,C$ 满足 $A<B<C$，那么 $\operatorname{LCP}(A,B), \operatorname{LCP}(B,C)\ge \operatorname{LCP}(A,C)$。

对于这题，显然有若 $a<b<c$，则 $a\operatorname{xor}c\ge \min(a\operatorname{xor}b,b\operatorname{xor}c)$。

所以只用考虑排序后两两相邻的最值即可。不妨设 $f_{i,j,k}$ 表示前 $i$ 个数，种类 $1$ 的末尾下标是 $j$，种类 $2$ 的末尾下标是 $k$ 的方案数。

又注意到 $j,k$ 必定有一个是 $i$，那么 $f_{i,j,0/1}$ 表示第 $i$ 个数在序列 $1/2$ 的末尾，另一个序列末尾下标为 $j$ 的方案数。

假设还是放在同一个序列末尾：
$$
f_{i,j,0/1}\leftarrow f_{i,j,0/1}+[a_i\operatorname {xor} a_{i-1}\ge k]f_{i-1,j,0/1}(j\neq i-1)
$$
否则：
$$
f_{i,i-1,0/1}\leftarrow f_{i,i-1,0/1}+[a_i\operatorname{xor} a_j\ge k]f_{i-1,j,1/0}(j\neq i-1)
$$

```cpp
#include <bits/stdc++.h>
using i64 = long long;
using u64 = unsigned long long;

constexpr int N = 2e5 + 10;
constexpr int M = 5e3 + 10;
constexpr int mod = 1e9 + 7;
int n;
u64 k1, k2;
u64 a[N];
int f[M][M][2];

inline int Plus(const int &x, const int &y) {
	return x + y >= mod ? x + y - mod : x + y;
}
inline int Minu(const int &x, const int &y) {
	return x - y < 0 ? x - y + mod : x - y;
}

int main() {
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);

	std::cin >> n >> k1 >> k2;
	for (int i = 1; i <= n; i++)	std::cin >> a[i];
	std::sort(a + 1, a + 1 + n);
	f[1][0][0] = 1;
	f[1][0][1] = 1;
	for (int i = 2; i <= n; i++) {
		for (int j = 0; j < i - 1; j++) {
			if ((a[i] ^ a[i - 1]) >= k1)
				f[i][j][0] = Plus(f[i][j][0], f[i - 1][j][0]);
			if ((a[i] ^ a[i - 1]) >= k2)
				f[i][j][1] = Plus(f[i][j][1], f[i - 1][j][1]);

			if (j == 0 || (a[i] ^ a[j]) >= k1)
				f[i][i - 1][0] = Plus(f[i][i - 1][0], f[i - 1][j][1]);
			if (j == 0 || (a[i] ^ a[j]) >= k2)
				f[i][i - 1][1] = Plus(f[i][i - 1][1], f[i - 1][j][0]);
		}
	}
	int ans = 0;
	for (int i = 0; i < n; i++)
		ans = Plus(ans, Plus(f[n][i][0], f[n][i][1]));
	std::cout << ans << '\n';
	return 0;
}
```

观察转移，发现前半部分若 $a_i\operatorname{xor} a_{i-1}\ge k$ 就直接继承，后半部分只有一个点的改变，可以直接压掉第一维。同时不妨对 $a_{i-1}$ 建出两棵 Trie 树，分别在叶子处维护 $f_{i,0/1}$ 的值。

```cpp
#include <bits/stdc++.h>
using i64 = long long;
using u64 = unsigned long long;

constexpr int N = 2e5 + 10;
constexpr int M = 61;
constexpr int mod = 1e9 + 7;

int n;
u64 k1, k2;
u64 a[N];

inline int Plus(const int &x, const int &y) {
	return x + y >= mod ? x + y - mod : x + y;
}

inline int Minu(const int &x, const int &y) {
	return x - y < 0 ? x - y + mod : x - y;
}

int tot;
struct node {
	std::array<int, 2> ch;
	int sum;
} tr[N * M * 2];
int rt[2], st[2];

u64 deg(const u64 &x, const int &k) {
	return x >> k & 1;
}

void insert(int u, const u64 &x, int val) {
	if (!val)
		return ;
	for (int i = M; i >= 0; i--) {
		if (!tr[u].ch[deg(x, i)])
			tr[u].ch[deg(x, i)] = ++tot;
		tr[u].sum = Plus(tr[u].sum, val);
		u = tr[u].ch[deg(x, i)];
	}
	tr[u].sum = Plus(tr[u].sum, val);
	return;
}

int query(int u, const u64 &x, const u64 &k) {
	int ans = 0;
	for (int i = M; i >= 0; i--) {
		if (deg(k, i) == 0)
			ans = Plus(ans, tr[tr[u].ch[deg(x, i) ^ 1]].sum);
		if (!tr[u].ch[deg(x, i) ^ deg(k, i)])
			return ans;
		u = tr[u].ch[deg(x, i) ^ deg(k, i)];
	}
	ans = Plus(ans, tr[u].sum);
	return ans;
}

int main() {
#ifdef HeratinoNelofus
	freopen("input.txt", "r", stdin);
#endif
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);

	std::cin >> n;
	std::cin >> k1 >> k2;
	for (int i = 1; i <= n; i++)
		std::cin >> a[i];
	std::sort(a + 1, a + 1 + n);

	rt[0] = ++tot;
	rt[1] = ++tot;
	st[0] = 1;
	st[1] = 1;

	// insert(rt[0], a[0], 1, M);
	// insert(rt[1], a[0], 1, M);
	for (int i = 2; i <= n; i++) {
		int res1 = query(rt[1], a[i], k1);	// f[i][1] 中 a[i] ^ a[j] >= k2 的
		int res2 = query(rt[0], a[i], k2);	// f[i][0] 中 a[i] ^ a[j] >= k1 的

			res1 = Plus(res1, st[1]);
			res2 = Plus(res2, st[0]);

		if ((a[i] ^ a[i - 1]) < k1)
			tr[rt[0]].ch[0] = tr[rt[0]].ch[1] = 0,
				tr[rt[0]].sum = 0, st[0] = 0;

		if ((a[i] ^ a[i - 1]) < k2)
			tr[rt[1]].ch[0] = tr[rt[1]].ch[1] = 0,
				tr[rt[1]].sum = 0, st[1] = 0;
		insert(rt[0], a[i - 1], res1);
		insert(rt[1], a[i - 1], res2);
	}
	int ans = Plus(tr[rt[0]].sum, tr[rt[1]].sum);
	std::cout << ans << '\n';
	return 0;
}
```
