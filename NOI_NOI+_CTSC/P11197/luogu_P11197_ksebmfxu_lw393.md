直接 $O(n\log^2)$ 冲过去！

发现这个题目限制其实等价于三位偏序。

我们转化一遍：定义 $p_{i,j}$ 表示 $j$ 在 $P(i)$ 中出现的位置，$t_i$ 表示 $i$ 在 $T$ 中出现的位置。

然后题意即为统计这样的 $(a,b)$ 的数量。$(a,b)$ 应满足 $t_a<t_b$，$p_{1,a}<p_{1,b},\ p_{2,a}<p_{2,b},\ p_{3,a}<p_{3,b}$ 或是 $p_{1,a}>p_{1,b},\ p_{2,a}>p_{2,b},\ p_{3,a}>p_{3,b}$。

然后我们发现可以做一次限制，强制 $p_{1,a}<p_{1,b},\ p_{2,a}<p_{2,b},\ p_{3,a}<p_{3,b}$。然后发现 $t_a < t_b$ 与 $t_b < t_a$ 均满足条件。而且都是合法的。因为只要交换 $a,b$ 即可。

然后就是对 $(p_{1,i},p_{2,i},p_{3,i})$ 这个三元组做三位偏序，用 cdq + 树状数组即可。

由于本题 $n\le 5\times 10^5$，所以需要卡常。我们会发现有一个地方：cdq 里面的 ```sort``` 其实是不需要的，因为左边有序右边也有序，可以直接归并。本人图了个方便，利用了 ```stable_sort```。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;

struct fenwick{
	vector<int>tree;
	int n;
	int lowbit(int x) { return x & (-x); }
	void build(int x) { n = x; tree.resize(x + 1); }
	void add(int k, int x) { for(int i = k; i <= n; i += lowbit(i)) tree[i] += x; }
	int sum(int k) { int ans = 0; for(int i = k; i > 0; i -= lowbit(i)) ans += tree[i]; return ans; }
	int query(int l, int r) { return sum(r) - sum(l - 1); }
}t1;

int a[N], b[N], c[N];
array<int, 3> p[N];
int ans;

void cdq(int l, int r) {
	if(l >= r) return;
	int mid = l + r >> 1;
	cdq(l, mid), cdq(mid + 1, r);
	stable_sort(p + l, p + mid + 1, [&](array<int, 3> a, array<int, 3> b) { return a[1] != b[1] ? a[1] < b[1] : a[2] < b[2]; });
	stable_sort(p + mid + 1, p + r + 1, [&](array<int, 3> a, array<int, 3> b) { return a[1] != b[1] ? a[1] < b[1] : a[2] < b[2]; });
	int i = l, j = mid + 1;
	while(j <= r) {
		while(i <= mid && p[i][1] < p[j][1])
			t1.add(p[i][2], 1), i++;
		ans += t1.sum(p[j][2]); j++;
	}
	for(int k = l; k <= i - 1; k++) t1.add(p[k][2], -1);
}

int t[N];

void solve() {
	int n; cin >> n; t1.build(n + 1);
	for(int i = 1; i <= n; i++) cin >> t[i];
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++) cin >> b[i];
	for(int i = 1; i <= n; i++) cin >> c[i];
	for(int i = 1; i <= n; i++) p[a[i]][0] = i;
	for(int i = 1; i <= n; i++) p[b[i]][1] = i;
	for(int i = 1; i <= n; i++) p[c[i]][2] = i;
	sort(p + 1, p + 1 + n, [&](array<int, 3> a, array<int, 3> b) { return a[0] != b[0] ? a[0] < b[0] : a[1] != b[1] ? a[1] < b[1] : a[2] < b[2]; });
	cdq(1, n);
	cout << ans << '\n';
}

signed main() {
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
