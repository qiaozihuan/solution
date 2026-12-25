交互库有长度为 $n$ 的序列 $a$，你可以多次询问 $l, r$，交互库返回 $\oplus_{i = l}^r a_i$ 结果的最高位（原式为 $0$ 则返回 $-1$），一次询问的代价为 $\frac{1}{r - l + 1}$，保证 $n = 100$，要求平局单组代价和 $\le 30$。

发现如果 $\text{ans}_{i, r}\neq \text{ans}_{i, l - 1}$ 则 $\text{ans}_{l, r} = \max(\text{ans}_{i, r}, \text{ans}_{i, l - 1})$，同理如果 $\text{ans}_{l, i}\neq \text{ans}_{r + 1, i}$ 则 $\text{ans}_{l, r} = \max(\text{ans}_{l, i}, \text{ans}_{r + 1, i})$。

发现越长的区间越便宜，考虑从大到小枚举区间长度 $len : n\sim 1$，找出所有长度为 $len$ 的答案未知的区间来查询，然后利用上述性质进行一轮推理。

时间复杂度 $\mathcal O(n^4)$，代价和平均大约 $8.5$。

:::success[展示[代码](https://codeforces.com/contest/2157/submission/389350464)]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int N = 105;
bool kn[N][N];
int ret, T, n, ans[N][N], a[N];
int get(int l, int r) {
	cout << "? " << l << ' ' << r << '\n', cin >> ret;
	return ret;
}
signed main() {
	cin >> T;
	while (T--) {
		cin >> n;
		for (int i = 1; i <= n; ++i) for (int j = i; j <= n; ++j)
			kn[i][j] = ans[i][j] = 0;
		for (int len = n; len >= 1; --len) {
			for (int l = 1, r = len; r <= n; ++l, ++r)
				if (!kn[l][r])
					kn[l][r] = 1, ans[l][r] = get(l, r);
			for (int l = 1; l <= n; ++l)
				for (int r = 1; r <= n; ++r)
					if (!kn[l][r]) {
						for (int i = l - 1; i >= 1; --i)
							if (kn[i][l - 1] and kn[i][r] and ans[i][l - 1] != ans[i][r])
								kn[l][r] = 1, ans[l][r] = max(ans[i][l - 1], ans[i][r]);
						for (int i = r + 1; i <= n; ++i)
							if (kn[l][i] and kn[r + 1][i] and ans[l][i] != ans[r + 1][i])
								kn[l][r] = 1, ans[l][r] = max(ans[r + 1][i], ans[l][i]);
					}
		}
		cout << "!\n";
		for (int i = 1; i <= n; ++i, cout << '\n')
			for (int j = i; j <= n; ++j) cout << ans[i][j] << ' ';
	}
	return 0;
}
```
:::
