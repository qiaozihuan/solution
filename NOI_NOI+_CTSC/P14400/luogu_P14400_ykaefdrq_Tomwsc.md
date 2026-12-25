一道比较普通的分块啊，感觉不至于黑，就标记的下放可能多了一点技巧。

## 思路

题目给定的操作十分特殊，线段树显然是不能维护的。同时，如此宽的时限使我们有了试探根号算法的勇气。

考虑分块。

因为我们只关心结果（最后得到的数），而不关心过程。所以观察一个数在进入一个整块 $[l, r]$ 之后会变成什么。容易发现，假设进入的数是 $a$，则：

- 当 $a\ge\max\{x_l,x_{l+1},\cdots,x_{r}\}$ 时，$a$ 不会发生变化。
- 否则，$a\leftarrow \max\{x_l,x_{l+1},\cdots,x_{r}\}$。

因此，对于每一个块，我们需要维护其所包含的最大值。同时，因为每当有一个数进入该块，就会有一个原始的数离开。所以我们还需要支持删除操作，故使用 `priority_queue` 或其它 STL。

考察散块的处理方法。发现难点在于不知道散块中的数的值，但因为这些数的值和其前面的数的值有紧密的联系，所以可以考虑先重构这些散块后再暴力模拟。

对于重构，我们需要知道究竟有哪些数曾经过该块，故在每次操作时需要打个 $tag$。然后再次观察操作的性质，发现每一个位置上的数一定会被操作时的最小的数覆盖，同时被覆盖的数又会后移。所以我们可以记录所有的操作的 $a$，然后重构时从前往后扫并用小根堆维护。每遇到大于堆顶的数，就将堆顶与该数互换。这样就搞定了。

时间复杂度是 $O(q\sqrt{n}\log n)$，实际跑得挺快。

## 代码

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;
using ull = unsigned long long;
using i128 = __int128;

using PII = pair<int, int>;
using PLL = pair<ll, ll>;

constexpr ll inf = (1ll << 62);
constexpr int N = 4e5 + 10;

template <typename T> void chkmax(T& a, T b) { a = max(a, b); }
template <typename T> void chkmin(T& a, T b) { a = min(a, b); }

int n, q, a[N], L[N], R[N], b[N], B, cnt;

priority_queue<int> Q1[N];
priority_queue<int, vector<int>, greater<int>> Q2[N];

void rebuild(int p) {
	if (Q2[p].empty()) {
		return;
	}
	for (int i = L[p]; i <= R[p]; i++) {
		if (Q2[p].top() < a[i]) {
			int k = Q2[p].top(); Q2[p].pop();
			Q2[p].push(a[i]);
			a[i] = k;
		}
	}
	while (!Q2[p].empty()) {
		Q2[p].pop();
	}
}

int query(int l, int r, int x) {
	int p = b[l], q = b[r];
	if (p == q) {
		rebuild(p);
		int cur = x;
		for (int i = l; i <= r; i++) {
			if (cur < a[i]) {
				swap(cur, a[i]);
			}
		}
		while (!Q1[p].empty()) {
			Q1[p].pop();
		}
		for (int i = L[p]; i <= R[p]; i++) {
			Q1[p].push(a[i]);
		}
		return cur;
	}
	int cur = x;
	rebuild(p);
	for (int i = l; i <= R[p]; i++) {
		if (a[i] > cur) {
			swap(a[i], cur);
		}
	}
	while (!Q1[p].empty()) {
		Q1[p].pop();
	}
	for (int i = L[p]; i <= R[p]; i++) {
		Q1[p].push(a[i]);
	}
	for (int i = p + 1; i < q; i++) {
		if (Q1[i].top() > cur) {
			int k = Q1[i].top(); Q1[i].pop();
			Q2[i].push(cur);
			Q1[i].push(cur);
			cur = k;
		}
	}
	rebuild(q);
	for (int i = L[q]; i <= r; i++) {
		if (a[i] > cur) {
			swap(a[i], cur);
		}
	}
	while (!Q1[q].empty()) {
		Q1[q].pop();
	}
	for (int i = L[q]; i <= R[q]; i++) {
		Q1[q].push(a[i]);
	}
	return cur;
}

void solve() {
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	B = sqrt(n);
	cnt = ceil(n * 1.0 / B);
	for (int i = 1; i <= cnt; i++) {
		L[i] = R[i - 1] + 1;
		R[i] = min(n, i * B);
		for (int j = L[i]; j <= R[i]; j++) {
			Q1[i].push(a[j]);
			b[j] = i;
		}
	}
	while (q--) {
		int l, r, p;
		cin >> l >> r >> p;
		if (l <= r) {
			cout << query(l, r, p) << "\n";
		} else {
			p = query(l, n, p);
			cout << query(1, r, p) << "\n";
		}
	}
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int t = 1;
	// cin >> t;
	while (t--) {
		solve();
	}
	return 0;
}
```
::::
