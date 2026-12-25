## 题意

求树上儿子到父亲的路径的条数，其中路径上所有点的点权之或的值大于等于 $k$ 的路径个数。

## 思路

以下讨论中，$dep_i$ 为点 $i$ 在树中的深度（最小为 $i$）。

首先很容易想到，同一个点 $x$ 向上走，点权或是只增不减的。因此第一个想法就是对每个 $x$ 进行类似二分的操作，来查找第一个路径点权或大于等于 $k$ 的点。

由此我们可以用 st 表维护从 $i$ 点开始，往上跳了$2^j$ 个点，这些点的点权或的值。统计答案的时候贪心地向上跳（类似找最近公共祖先）直到找到第一个点（假设为 $now$），然后直接将答案增加 $dep_{now}$ 即可，意为 $now$ 及其祖先到 $i$ 的路径都符合要求（因为只增不减）。

特别的，如果 $a_i$ 本身就比 $k$ 大，直接加上 $dep_i$ 即可。

但这样写的空间复杂度是 $O(n \log n)$ 的，无法通过子任务 2。

-----

观察子任务 2，发现这个子任务里的树退化成了一条链，而链具有很好的性质。我们可以把原问题直接丢到序列上来做，转换成如下问题：

找到区间 $[l,r](l \le r)$ 的个数，使得 $a_l \vee a_{l+1} \vee a_{l+2} \vee \dots \vee a_r \le k$。

这样就没有必要使用 st 表来存储了，使用空间复杂度为 $O(n)$ 的线段树即可。枚举每个 $i=l$，尽量大地二分 $r$。

处理的时候如果时间复杂度要做到 $O(n \log n)$，应该是要打线段树上二分的，但由于不太好理解，代码里直接写了二分套线段树，亦可过（只要稍微注意 $i$ 的枚举顺序是从前到后，以便于提前退出剪枝）。

## 代码

```
#include <bits/stdc++.h>
using namespace std;
int a[1000006], dep[1000005];
int st[1000005][21], mx[1000005][21];
vector <int> edge[1000005];

void dfs(int x) {
	for (auto i : edge[x]) {
		dep[i] = dep[x] + 1;
		dfs(i);
	}
	return; 
}
pair <int, int> xy[1000005];
int tree[4 * 1000005];
void init(int x, int l, int r) {
	if (l == r) {
		tree[x] = a[l];
		return;
	}int m = (l + r) >> 1;
	init(x << 1, l, m);
	init((x << 1) | 1, m + 1, r);
	tree[x] = tree[x << 1] | tree[(x << 1) | 1];
	return;
}

int ask(int L, int R, int x, int l, int r) {
	if (L <= l && r <= R) {
		return tree[x];
	}
	int m = (l + r) >> 1;
	int ans = 0;
	if (L <= m) {
		ans |= ask(L, R, (x << 1), l, m);
	}
	if (R > m) {
		ans |= ask(L, R, (x << 1) | 1, m + 1, r);
	}return ans;
}

signed main() {
	int n, k;
	cin >> n >> k;
	for (int i = 1; i <= n; i++) {
		scanf("%d", &a[i]);
	}
	
	bool flag = 1;
	for (int i = 1; i< n; i++) {
		scanf("%d%d", &xy[i].first, &xy[i].second);
		if (xy[i].first != i || xy[i].second != i + 1) {
			flag = 0;
		}
	}
	if (flag) {
		init(1, 1, n);
		long long ans = 0;
		for (int i = 1; i <= n; i++) {
			if (ask(i, n, 1, 1, n) < k)break;
			if (a[i] >= k) {
				ans += n - i + 1;
				continue;
			}
			int l = i, r = n, temp = n;
			while (l <= r) {
				int mid = (l + r) >> 1;
				if (ask(i, mid, 1, 1, n) >= k) {
					r = mid - 1;
					temp = mid;
				}else {
					l = mid + 1;
				}
			}
			ans += n - temp + 1;
		}cout << ans;
		return 0;
	}
	for (int i = 1; i< n; i++) {
		edge[xy[i].first].push_back(xy[i].second);
		st[xy[i].second][0] = xy[i].first;
		mx[xy[i].second][0] = a[xy[i].first];
	}
	for (int j = 1; j <= 20; j++) {
		for (int i = 1; i <= n; i++) {
			st[i][j] = st[st[i][j - 1]][j - 1];
			mx[i][j] = mx[i][j - 1] | mx[st[i][j - 1]][j - 1];
		}
	}
	for (int i = 1; i <= n; i++) {
		if (!st[i][0]) {
			dep[i] = 1;
			dfs(i);
		}
	}
	long long ans = 0;
	for (int i = 1; i <= n; i++) {
		int now = i;
		if (a[now] >= k) {
			ans += dep[now];
			continue;
		}
		int sum = a[now];
		for (int j = 20; j >= 0; j--) {
			if (st[now][j]) {
				if ((sum | mx[now][j]) < k) {
					sum |= mx[now][j];
					now = st[now][j];
				}
			}
		}
		ans += dep[st[now][0]];
	}
	cout << ans;
	return 0;
}
```
