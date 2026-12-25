独立切的第多少个紫来着。不数了。

考虑如果所有的题的评价完全相同会怎样。选择一个子集，并将子集内部的元素进行全排列，发现答案是 $f_i=\displaystyle \sum_{i=0}^nC_i^n\times i!=\sum_{i=0}^n\frac {n!}{i!}$。这东西显然有递推式 $f_i=if_{i-1}+1$。

定义 $c_i$ 是评价集合为 $i$ 的题目的个数，$a_i=f_{c_i}-1$，即选出至少一个评价集合为 $i$ 的集合并全排列的方案数。设 $dp_S$ 为最后一道题的集合为 $S$ 的方案数。枚举上一个出现的集合，转移显然：$dp_S=c_S(1+\displaystyle\sum_{T\in S,T\not =S}dp_T)$。直接做是 $O(3^m)$ 的，用 meet-in-the-middle 优化可以做到 $O(2.828^m)$，不可过。据说有 $O(2.445^m)$ 的做法（？

考虑枚举 $t=|S|$，对于每个 $t$，先做出 $t=|S|$ 的集合的答案，然后再把 $t\leq|S|$ 的集合的 $dp$ 值单独存下来做个 ```FWT```，下一轮计算直接使用。这样就强行钦定了一个转移顺序，可以做到 $O(n+2^mm^2)$。

code:
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 1050000
#define M 1000000007
#define int long long

int a[N], val[N] = {1}, c[N], n, m, ans;
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	for (int i = 1; i < N; i++)
		val[i] = (val[i - 1] * i + 1) % M;
	cin >> n >> m;
	for (int i = 0; i < m; i++) {
		string s;
		cin >> s;
		for (int j = 0; j < n; j++)
			c[j] += (s[j] == 'H') << i;
	}
	for (int i = 0; i < n; i++)
		a[c[i]]++;
	for (int i = 0; i < (1 << m); i++)
		a[i] = (val[a[i]] + M - 1) % M;
	memset(c, 0, sizeof(c));
	for (int i = 0; i < (1 << m); i++)
		c[i] = a[0] + 1;
	ans = a[0];
	for (int t = 1; t <= m; t++) {
		for (int i = 0; i < (1 << m); i++)
			if (__builtin_popcount(i) == t)
				a[i] = a[i] * c[i] % M, ans += a[i];
		memset(c, 0, sizeof(c)), c[0] = 1;
		for (int i = 0; i < (1 << m); i++)
			if (__builtin_popcount(i) <= t)
				c[i] += a[i];
		for (int j = 0; j < m; j++)
			for (int i = 0; i < (1 << m); i++)
				if (i & (1 << j))
					c[i] += c[i ^ (1 << j)];
		for (int i = 0; i < (1 << m); i++)
			c[i] %= M;
	}
	cout << ans % M;
}
```
