并不难注意到排列 $T$ 是无用的。\
考虑令 $pa_{a_i} = i$，并类似地定义 $pb, pc$，则条件等价于对满足如下条件的**有序**数对 $(i, j)$ 计数：

$$pa_i \lt pa_j, pb_i \lt pb_j, pc_i \lt pc_j$$

这是三维偏序板子，可以用 CDQ 分治在 $O(n \log^2 n)$ 的复杂度内冲过去。

----------

学到了一种 $O(n \log n)$ 计算三维偏序的做法（容斥）。

具体地，设 $S_1$ 表示满足 $pa, pb$ 限制（二维偏序）的数对个数，$S_2$ 表示满足 $pb, pc$ 限制，$S_3$ 表示满足 $pa, pc$ 限制。

根据容斥原理，答案为：

$$\frac{|S_1 \cap S_2| + |S_1 \cap S_3| + |S_2 \cap S_3| - |(S_1 \cap S_2) \cup (S_1 \cap S_3) \cup (S_2 \cap S_3)|}{2}$$

其中二维偏序是好算的，难点在于二维偏序的并。\
由于 $pa, pb, pc$ 都是排列，大小关系只有 `<` 和 `>` 两种情况，因此所有数对 $(i, j)$ 都会被包含在这个并集里面。
故并的大小为 $\frac{n(n-1)}{2}$。

## Code

$O(n \log n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 5;
int n, p[N];
struct node { int a, b, c; } a[N], t[N];
bool cmpa(node a, node b) { return a.a < b.a; }
bool cmpb(node a, node b) { return a.b < b.b; }
bool cmpc(node a, node b) { return a.c < b.c; }

int tr[N];
inline void add(int x) { for ( ; x < N; x += x & -x) tr[x]++; }
inline int ask(int x) { int res = 0; for ( ; x; x -= x & -x) res += tr[x]; return res; }
long long ans;

int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%d", &p[i]);
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].a = i;
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].b = i;
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].c = i;

	sort(a + 1, a + 1 + n, cmpa);
	for (int i = 1; i <= n; i++) ans += ask(a[i].b), add(a[i].b);
	for (int i = 0; i < N; i++) tr[i] = 0;
	for (int i = 1; i <= n; i++) ans += ask(a[i].c), add(a[i].c);
	for (int i = 0; i < N; i++) tr[i] = 0;
	sort(a + 1, a + 1 + n, cmpb);
	for (int i = 1; i <= n; i++) ans += ask(a[i].c), add(a[i].c);
	
	printf("%lld\n", (ans - (n - 1) * 1ll * n / 2) >> 1);
	return 0;
}
```

$O(n \log^2 n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 5;
int n, p[N];
struct node { int a, b, c; } a[N], t[N];
bool cmp(node a, node b) { return a.a < b.a; }

int tr[N];
inline void add(int x, int d) { for ( ; x < N; x += x & -x) tr[x] += d; }
inline int ask(int x) { int res = 0; for ( ; x; x -= x & -x) res += tr[x]; return res; }
long long ans;
void solve(int l, int r) {
	if (l == r) return;
	int mid = l + r >> 1;
	solve(l, mid), solve(mid + 1, r);
	for (int i = l, j = l, k = mid + 1; i <= r; i++) {
		if ((k > r) || (j <= mid && a[j].b < a[k].b)) t[i] = a[j], add(a[j].c, 1), j++;
		else t[i] = a[k], ans += ask(a[k].c), k++;
	}
	for (int i = l; i <= mid; i++) add(a[i].c, -1);
	for (int i = l; i <= r; i++) a[i] = t[i];
}

int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%d", &p[i]);
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].a = i;
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].b = i;
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), a[x].c = i;
	sort(a + 1, a + 1 + n, cmp);
//	for (int i = 1; i <= n; i++) cout << a[i].a << ' ' << a[i].b << ' ' << a[i].c << endl;
	solve(1, n);
	printf("%lld\n", ans);
	return 0;
}
```
