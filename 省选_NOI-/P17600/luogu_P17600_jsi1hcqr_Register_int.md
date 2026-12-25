先考虑答案的下界。找到一列使得包含这一列的元素数量尽可能多，设这个数量为 $k$，那么你要把这些元素放进去至少会造成 $\max(0,2k-n-1)$ 次相邻。

接下来我们构造这个下界。首先一个显然的观察是，我们能构造出来只使用 $k$ 个位置的方案。证明考虑贪心，按左端点排序贪心，用堆维护所有目前能放的右端点即可，放不了的话可以直接推出有 $k+1$ 个重叠，与 $k$ 的最大性矛盾。我们把这些位置分为两类：

1. 只包含一个区间的位置。设有 $x$ 个。
2. 包含两个及以上区间的位置 ，有 $k-x$ 个。

那么我们有 $x+2(k-x)\le n$，于是二类位置我们都可以分配一个单独的空位和一个隔断，保证不产生任何贡献。有这样一个较为简单的构造：

- 从左往右，先用放一个空一个的方式填入所有第二类位置。
- 然后用同样的方式继续填入第一类位置。
- 剩余的第一类位置从右往左填入空位。

答案就达到了下界 $\max(0,2k-n-1)$。时间复杂度 $\mathcal{O}(n\log n)$。
:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef pair<int, int> pii;

const int MAXN = 2e5 + 10;

int T, n, l[MAXN], r[MAXN], id[MAXN];

int col[MAXN], tp, cnt[MAXN], pos[MAXN]; 

int main() {
	for (scanf("%d", &T); T--; ) {
		scanf("%d", &n);
		for (int i = 1; i <= n; i++) scanf("%d%d", &l[i], &r[i]);
		for (int i = 1; i <= n; i++) id[i] = i;
		sort(id + 1, id + n + 1, [&](int i, int j) { return l[i] < l[j]; });
		priority_queue<pii, vector<pii>, greater<pii>> q; tp = 0;
		for (int i = 1; i <= n; i++) {
			if (!q.empty() && q.top().first < l[id[i]]) {
				col[id[i]] = q.top().second, q.pop();
			} else col[id[i]] = ++tp; q.emplace(r[id[i]], col[id[i]]);
		}
		printf("%d\n", max(0, tp * 2 - n - 1)); int p = 1;
		for (int i = 1; i <= n; i++) ++cnt[col[i]];
		for (int i = 1; i <= tp; i++) {
			if (cnt[i] > 1) pos[i] = p, p += 2;
		}
		for (int i = 1; i <= tp; i++) {
			if (cnt[i] > 1) continue;
			pos[i] = p, p & 1 ? p += 2 : p -= 2;
			if (p > n) p == n + 1 ? --p : p -= 3;
		}
		for (int i = 1; i <= n; i++) printf("%d ", pos[col[i]]); puts("");
		for (int i = 1; i <= tp; i++) cnt[i] = 0;
	}
}
```
:::
