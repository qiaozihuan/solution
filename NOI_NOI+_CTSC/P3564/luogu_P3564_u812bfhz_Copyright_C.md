### 题意

给定一个由 $\texttt p$ 和 $\texttt j$ 组成的长度为 $n$ 的字符串，取一个子串 $S$，使得不管从左往右还是从右往左取，都保证每时每刻已取出的 $\texttt p$ 的个数不小于 $\texttt j$ 的个数。求 $\max\ \lvert S\rvert$。

### 解析

显然，我们可以把 $\texttt p$ 设为 $1$，把 $\texttt j$ 设为 $-1$，计算前缀和。

设 $a[i]$ 表示前缀和数组，那么我们发现：**$\boldsymbol{a[l-1]}$ 是区间 $\boldsymbol{[l-1,r]}$ 的最小值，而 $\boldsymbol{a[r]}$ 是区间 $\boldsymbol{[l-1,r]}$ 的最大值。**

所以我们要找到一个 **最小值在左端，而最大值在右端的最大区间**，显然单调栈维护。

### Talk is cheap. Show me the code.

```cpp
#include <bits/stdc++.h>
#define lp p << 1
#define rp p << 1 | 1
using namespace std;

constexpr int MAXN = 1e6 + 5;
int n, a[MAXN], r[MAXN], ans;
string ss;
stack<int> s;
struct SegTree {
	int l, r, c;
} st[MAXN << 2];

void build(int s, int t, int p) {
	st[p].l = s, st[p].r = t;
	if (s == t) {
		st[p].c = s;
		return;
	}
	int mid = (s + t) >> 1;
	build(s, mid, lp);
	build(mid + 1, t, rp);
	st[p].c = a[st[lp].c] > a[st[rp].c] ? st[lp].c : st[rp].c;
}

int sum(int l, int r, int p) {
	int s = st[p].l, t = st[p].r;
	if (l <= s && t <= r) return st[p].c;
	int mid = (s + t) >> 1;
	if (l > mid) return sum(l, r, rp);
	if (mid >= r) return sum(l, r, lp);
	int res1 = sum(l, r, lp), res2 = sum(l, r, rp);
	return a[res1] > a[res2] ? res1 : res2;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cin >> n >> ss;
	for (int i = 1; i <= n; i++) a[i] = a[i - 1] + (ss[i - 1] == 'p' ? 1 : -1);
	build(1, n, 1);
	s.push(n);
	for (int i = n - 1; i >= 0; i--) {
		while (!s.empty() && a[i] <= a[s.top()]) s.pop();
		// 找到i向右最远扩展到哪
		r[i] = s.empty() ? n : s.top() - 1;
		s.push(i);
		// sum(i+1,r[i],1)返回i+1到r[i]中最大的a的下标
		// 最大的a的下标，就是题目要求中满足题意的r，再减去i，就是以i为左端点这个满足题意最长的区间的长度
		// 枚举i，找最大值即可
		if (i + 1 <= r[i]) ans = max(ans, sum(i + 1, r[i], 1) - i);
	}
	cout << ans << '\n';
	
	return 0;
}
```
