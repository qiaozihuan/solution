这么可爱的数据结构题当然要分块啦！

鉴于题解中还不存在分块做法，因此来一个分块题解。时间复杂度 $O(n B \log{B})$。实测 $B$ 取 $180$ 时较优。

## Part 1：max 的经典 trick

看到这种 $a_ia_j \le \max_{k=i}^{j} a_k$ 的条件，自然会想到把 $a_i$ 除过去。这样当我们从 $1$ 到 $n$ 枚举 $j$ 的时候，每个 $i$ 就对应着唯一的 $\dfrac{\max_{k=i}^{j}a_k}{a_i}$。可以考虑维护这坨东西。

注意到 $a_i$ 是固定的。只需要维护分子。这时候就有一个经典 trick，就是一个 $a_j$ 只会改变前边一段的 $i$ 的分子值（也就是 $a_j$ 作为最大值的这一些 $i$）。而这一段我们可以用单调栈轻松找到。

那么原题就转化成了：从 $1$ 到 $n$ 依次考虑每个数 $j$，此时找到以 $a_j$ 为最大值的最后一个 $pos$，然后把 $pos$ 到 $j$ 这一段的最大值（分子）改为 $a_j$。然后查询前缀 $\ge a_j$ 的数的个数。

## Part 2：数据结构——分块！

这东西显然分块。

### 1. `query`

考虑我们要找到每个块中 $\ge x$ 的数的个数。这其实我们每个块从大到小排序。

注意到分母 $a_i$ 永远不变。所以如果一个块分子都一样了，那么其实就是按分母从小到大排序。这个东西显然可以提前排好序。

这样查询时每个块二分就好了。

### 2. `change`

如果这个标记已经覆盖了这一整个块，那么我们就把 `tag` 赋个值。这时候，我们无需排序，因为我们已经按 $a_i$ 从小到大排序了。

散块重新建一下，然后排序。

## Part 3：AC code

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ld = long double;

const int B = 200;
const int N = 1e5 + 5;
int n, st[N], top;
int a[N], l[N], r[N], belong[N], tot;
int sort_a[N], c[N], tag[N];
ld b[N];
ll ans;

void init () {
	tot = (n + B - 1) / B;
	for (int i = 1; i <= tot; ++i) {
		l[i] = r[i - 1] + 1, r[i] = i * B;
		if (r[i] > n) r[i] = n;
		for (int j = l[i]; j <= r[i]; ++j) 
			belong[j] = i, sort_a[j] = a[j];
		
		sort(sort_a + l[i], sort_a + r[i] + 1, greater<int>());
		tag[i] = 0;
	}
}

void pushdown (int id) {
	if (tag[id] == -1) return ;
	for (int i = l[id]; i <= r[id]; ++i)
		b[i] = 1.0 * tag[id] / sort_a[i], c[i] = tag[id];
	tag[id] = -1;
}

void change_big (int id, int L, int R, int val) {
	pushdown(id);
	for (int i = L; i <= R; ++i) c[i] = val;
	for (int i = l[id]; i <= r[id]; ++i)
		b[i] = 1.0 * c[i] / a[i];
	sort(b + l[id], b + r[id] + 1);
}

void change (int L, int R, int val) {
	if (belong[L] == belong[R]) {
		change_big(belong[L], L, R, val);
		return ;
	}
	int id_l = belong[L], id_r = belong[R];
	change_big(id_l, L, r[id_l], val);
	change_big(id_r, l[id_r], R, val);
	for (int i = id_l + 1; i < id_r; ++i)
		tag[i] = val;
}

int query_small (int id, int L, int R, int x) {
	pushdown(id);
	int res = 0;
	for (int i = L; i <= R; ++i)
		if (1ll * x * a[i] <= c[i])
			res++;
	return res;
}

int query_big (int id, ld x) {
	if (tag[id] == -1) {
		int pos = lower_bound(b + l[id], b + r[id] + 1, x) - b;
		return r[id] - pos + 1;
	} else {
		int pos = lower_bound(sort_a + l[id], sort_a + r[id] + 1, int(tag[id] / x), greater<int>()) - sort_a;
		return r[id] - pos + 1;
	}
}

int query (int L, int R, int x) {
	if (belong[L] == belong[R])
		return query_small(belong[L], L, R, x);
	int id_l = belong[L], id_r = belong[R];
	int res = query_small(id_l, L, r[id_l], x);
	res += query_small(id_r, l[id_r], R, x);
	for (int i = id_l + 1; i < id_r; ++i)
		res += query_big(i, x * 1.0);
	return res;
}

int main () {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	for (int i = 1; i <= n; ++i)
		cin >> a[i];
	a[0] = 1e9;
	
	init();
	
	st[++top] = 0;
	for (int i = 1; i <= n; ++i) {
		while (top && a[st[top]] < a[i]) --top;
		int pos = st[top] + 1;
		st[++top] = i;
		
		change(pos, i, a[i]);
		ans += query(1, i, a[i]);
	}
	
	cout << ans << '\n';
	return 0;
}
```
