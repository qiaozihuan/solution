[题目传送门](https://www.luogu.com.cn/problem/P6080)

### 题意

给定一个长度为 $N$ 的整数串 $A$ 和一个长度为 $K\ (K\le N)$ 的整数串 $B$，$A$ 和 $B$ 中的元素均为不大于 $S$ 的正整数。

定义两个串是相等的，当且仅当两个串的长度相当，且两个串中，对于任意的 $i$，第 $i$ 个元素在两个串中的排名是一样的。

求在 $A$ 的所有长度等于 $K$ 的子串中，有多少子串与 $B$ 相等。

### 暴力出奇迹

考虑暴力算法，枚举 $A$ 每个子串，查看排名并与 $B$ 匹配。可以用树状数组维护子串排名，枚举子串时便可以 $O(N)$ 查询排名。去重后辅之用桶存储 $A_i$ 个数，易得暴力代码：

```cpp
#include <bits/stdc++.h>
#define lowbit(x) x & -x
using namespace std;

constexpr int MAXN = 5e5 + 5, MAXS = 10005;
int n, k, s, a[MAXN], b[MAXN], r[MAXN], ans; // r[]存排名
int cnt[MAXN], i, j; // cnt[]存桶
int c[MAXS]; // 树状数组

inline void add(int x, int k) {
	while (x <= s) {
		c[x] += k;
		x += lowbit(x);
	}
}

inline int sum(int x) {
	int res = 0;
	while (x != 0) {
		res += c[x];
		x -= lowbit(x);
	}
	return res;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cin >> n >> k >> s;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= k; i++) cin >> b[i], r[i] = b[i];
	sort(r + 1, r + k + 1);
	int len = unique(r + 1, r + k + 1) - r - 1;
	for (int i = 1; i <= k; i++)
		b[i] = lower_bound(r + 1, r + len + 1, b[i]) - r; // 类似离散化
	for (int i = 1; i <= k; i++) {
		if (cnt[a[i]] == 0) add(a[i], 1);
		cnt[a[i]]++;
	}
	bool flag = 1;
	for (int i = 1; i <= k; i++)
		if (sum(a[i]) != b[i]) {
			flag = 0;
			break;
		}
	if (flag) r[++ans] = 1;
	for (int i = 1; i <= n - k; i++) {
		if (cnt[a[i]] == 1) add(a[i], -1);
		cnt[a[i]]--;
		if (cnt[a[i + k]] == 0) add(a[i + k], 1);
		cnt[a[i + k]]++;
		bool flag = 1;
		for (int j = i; j <= i + k - 1; j++)
			if (b[j - i + 1] != sum(a[j + 1])) {
				flag = 0;
				break;
			}
		if (flag) r[++ans] = i + 1;
	}
	cout << ans << '\n';
	for (int i = 1; i <= ans; i++) cout << r[i] << '\n';

	return 0;
}
```

**暴力代码理论时间复杂度 $\boldsymbol{O(NK\log N)}$，可以得到 82pts 的好成绩。**

### KMP

为了追求满分，我们再来想想~~难想~~的 KMP。

我们仍要比较两串是否相等，但现在我们有了 $next$ 数组，我们可以让 $next$ 存储 $B$ 的排名，就可以用 KMP 算法~~愉快地~~切掉此题啦……吗？

且慢！去重又变为一个新问题：我们只需比较 $A_i$ 和 $B_{j+1}$ 吗？不然。由于没有了桶，我们必须在去重时比较小于等于的数和小于的数，才能避免相同的数排名查询出错。时间复杂度 $O(N\log N)$。

```cpp
#include <bits/stdc++.h>
#define lowbit(x) x & -x
using namespace std;

constexpr int MAXN = 5e5 + 5, MAXS = 10005;
int n, k, s, a[MAXN], b[MAXN], r[MAXN], ans;
int nxt[MAXN], equ[MAXN], les[MAXN];
int c[MAXS];

inline void add(int x, int k) {
	while (x <= s) {
		c[x] += k;
		x += lowbit(x);
	}
}

inline int sum(int x) {
	int res = 0;
	while (x != 0) {
		res += c[x];
		x -= lowbit(x);
	}
	return res;
}

void get_nxt() {
	memset(c, 0, sizeof(c));
	for (int i = 2, j = 0; i <= k; i++) {
		add(b[i], 1);
		while (j > 0 && (sum(b[i]) != equ[j + 1] || sum(b[i] - 1) != les[j + 1])) {
			for (int kk = i - j; kk < i - nxt[j]; kk++) add(b[kk], -1);
			j = nxt[j];
		}
		if (sum(b[i]) == equ[j + 1] || sum(b[i] - 1) == les[j + 1]) j++;
		nxt[i] = j;
	}
}

void kmp() {
	get_nxt();
	memset(c, 0, sizeof(c));
	for (int i = 1, j = 0; i <= n; i++) {
		add(a[i], 1);
		while (j > 0 && (sum(a[i]) != equ[j + 1] || sum(a[i] - 1) != les[j + 1])) {
			for (int kk = i - j; kk < i - nxt[j]; kk++) add(a[kk], -1);
			j = nxt[j];
		}
		if (sum(a[i]) == equ[j + 1] || sum(a[i] - 1) == les[j + 1]) j++;
		if (j == k) r[++ans] = i - j + 1;
	}
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cin >> n >> k >> s;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= k; i++) {
		cin >> b[i];
		add(b[i], 1);
		equ[i] = sum(b[i]);
		les[i] = sum(b[i] - 1);
	}
	kmp();
	cout << ans << '\n';
	for (int i = 1; i <= ans; i++) cout << r[i] << '\n';
	
	return 0;
}
```
