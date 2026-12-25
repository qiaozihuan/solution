观察题目，可以发现如下几条性质：

1. $n$ 为偶数时，无解；
2. 令 $m = 2^x \times (2y + 1)$，当 $x$ 为奇数时，无解；
3. 一种答案序列中的所有数成对出现，且这种答案序列具有普遍性。

证明略。

不难发现序列构造与 $2^x$ 无关，故去掉 $2^x$。

那么令 $k = a_{\frac{n + 1}{2}} = 2y + 1$，原序列会转化为 $a_1,a_2,\cdots,a_{\frac{n - 1}{2}},a_{\frac{n + 1}{2}},a_{\frac{n - 1}{2}},\cdots,a_2,a_1$。

令这个序列为 $a^{'}$，则一定存在 $2a_1^{'}$ 是 $2$ 的幂，又可以证明 $a^{'}$ 中的所有数都是奇数，那么 $a_1 = 1$。

于是我们考虑构造的过程，首先可以观察到 $\frac{n - 1}{2}$ 就相当于将 $k$ 转化为 $1$ 的次数。

考虑如何转化 $k$ 最优。可以发现一定是在大于 $k$ 的 $2$ 的幂找到最小的一个，令这个数为 $2^i$，那么 $k$ 的下一个数是 $2^i - k$。

对于 $k$，一定有 $2^{i - 1} < k < 2^i$，那么 $2^i - k < 2^{i - 1} < k$，保证了单调性。那么每次令 $k^{'} = 2^i - k$，不断找到新的 $k$，统计次数即可。

单次迭代至少减去一半，故时间复杂度为 $O(T \log m)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

long long a[63];

void solve() {
	int n, cnt = 0; long long m; cin >> n >> m;
	while (m % 2 == 0)
		m /= 2, cnt++;
	if ((cnt & 1) || !(n & 1))
		return void(cout << "NO\n");
	cnt = 0; int p = upper_bound(a + 1, a + 63, m) - a;
	for (; p && m > 1; p--) {
		while (a[p - 1] > m)
			p--;
		m = a[p] - m, cnt++;
	} if (cnt * 2 > n)
		cout << "NO\n";
	else
		cout << "YES\n";
}

int main() {
	cin.tie(0)->sync_with_stdio(false);
	int T; cin >> T; a[0] = 1;
	for (int i = 1; i <= 62; i++)
		a[i] = a[i - 1] * 2;
	while (T--) 
		solve();
	return 0;
}
```
