被卡常了，不然就第一次场切紫了呜呜。

首先这个问题和类似于划分子段的问题很像，于是列出 dp 方程，设 $f_{i,j}$ 表示当前已加入了前 $i$ 个人，且第 $j$ 至第 $i$ 个人为一组时字典序最大的分组方案的权值，同时设 $g_{i,j}$ 表示该方案所分的组数。那么我们需要找出最大的 $k$ 使得 $\sum_{l=k}^{j-1} v_l>\sum_{l=j}^i v_l$，这一步可以使用前缀和与二分优化。找出了这个 $k$ 之后，即可更新 $f_{i,j}=f_{j-1,k}+(g_{j-1,k}+1)\times j$，并且 $g_{i,j}=g_{j-1,k}+1$。最终答案即为 $f_{i,i}+(g_{i,i}+1)\times (i+1)$

考虑优化。

我们的 dp 过程相当于是确定当前的最后一组，然后每次找当前组的上一组，那么可以使用根号分治的思想，我们只记录 $j-i+1\le \sqrt n$ 的 $f_{i,j}$ 与 $g_{i,j}$，如果找到的上一组的长度大于 $\sqrt n$，则继续找上一组，否则可以直接求答案，复杂度为 $O(n \sqrt n \log n)$。

如果被卡常了，可以尝试把“块长”调到 $200$。

``` cpp
#include <bits/stdc++.h>
using namespace std;
long long f[100005][205], g[100005][205], a[100005], q[100005];
int bl[100005], br[100005], cnt;

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int n;
	cin >> n;
	int B = 200;
	q[0] = 10000000000000;
	for (int i = 1; i <= n; i++)
		cin >> a[i], q[i] = q[i - 1] + a[i];
	for (int i = 1; i <= n; i++) {
		for (int j = max(1, i - B + 1); j <= i; j++) {
			int ll = j, rr = i;
			cnt = 0;
			bl[++cnt] = ll, br[cnt] = rr;
			while (1) {
				int l = 0, r = ll - 1, ans = -1;
				while (l <= r) {
					int mid = (l + r) / 2;
					if (q[ll - 1] - q[mid - 1] > q[rr] - q[ll - 1]) {
						ans = mid;
						l = mid + 1;
					} else
						r = mid - 1;
				}
				bl[++cnt] = ans, br[cnt] = ll - 1;
				rr = ll - 1, ll = ans;
				if (rr - ll + 1 <= B || ans == 0)
					break;
			}
			int gg = 0;
			if (bl[cnt] != 0) {
				gg = g[br[cnt]][br[cnt] - bl[cnt] + 1];
				f[i][i - j + 1] = f[br[cnt]][br[cnt] - bl[cnt] + 1];
			}
			for (int k = cnt - 1; k >= 1; k--) {
				f[i][i - j + 1] += 1LL * (gg + 1) * bl[k];
				gg++;
			}
			g[i][i - j + 1] = gg;
		}
		cout << f[i][1] + 1LL * (g[i][1] + 1) * (i + 1) << " ";
	}
}
```
