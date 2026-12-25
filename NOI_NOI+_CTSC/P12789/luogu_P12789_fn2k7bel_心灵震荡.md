考虑设 $f_{l, r}$ 表示完全删空区间 $[l, r]$，能得到的 $\sum k$ 的最大值。

最后答案一定形如一些不交的区间 $[l_1, r_1], [l_2, r_2], \dots, [l_m, r_m]$ 全部删空。因此在求出 $f$ 后可以直接写一个 DP 来求解答案。

由于选定的区间可以有嵌套关系，直接转移是没办法的。

不难发现，对于一个最终删空的区间而言，它能否被删空，以及最后到底产生了多少贡献，只和它内部选了多少次区间有关（每次操作消耗一个 $r$）。

自然地想到 $g_{l, r, i} \in \{0, 1\}$ 表示区间 $[l, r]$ 中是否有可能总共进行了 $i$ 次删空操作（选定的区间可以有嵌套）。这里不要求 $[l, r]$ 被删空。

转移有三种：
- 无代价扩展区间：$g_{l, r, i} \gets g_{l+1, r, i} \lor g_{l, r-1, i}$；
- 合并两个区间：$g_{l, r, i} \gets g_{l, j, p} \lor g_{j+1, r, i-p}$。
- 选定当前区间：$g_{l, r, i} \gets g_{l, r, i-1}$（要求操作 $(i-1)$ 次后区间中总和是 $d$ 的倍数）。

进一步地，我们发现当 $l, r$ 固定时，$g_{l, r, i} = 1$ 的 $i$ 居然是一段前缀。这其实很好理解，由于区间嵌套满足树形结构，只要存在一个 $p$ 个区间的方案，就可以删掉一个最外层区间做到 $(p-1)$ 次。

因此只需要维护这个分界点位置。状态变为 $O(n^2)$。分别考虑三种转移对分界点的影响即可。

总时间复杂度 $O(n^3)$。

好像其实写 $O(n^4/w)$ 也能过？

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 505;

int f[N][N], h[N], mxg[N][N];
int s[N], a[N], n, D, R, ans; 

void solve()
{
	cin >> n >> D >> R;
	for(int i = 1; i <= n; i++) cin >> a[i], s[i] = s[i - 1] + a[i];
	memset(f, -0x3f, sizeof f);
	memset(mxg, 0, sizeof mxg);
	for(int len = 1; len <= n; len++)
	{
		for(int l = 1; l + len - 1 <= n; l++)
		{
			int r = l + len - 1;
			mxg[l][r] = 0;
			
			for(int k = 0; k <= len; k++)
				mxg[l][r] = max(mxg[l][r - 1], mxg[l + 1][r]);
			for(int i = l; i < r; i++)
				mxg[l][r] = max(mxg[l][r], mxg[l][i] + mxg[i + 1][r]);
			
			int mm = mxg[l][r];
			
			<%
				int sum = s[r] - s[l - 1] - mm * R;
				if(sum >= R && (sum - R) % D == 0) mxg[l][r]++;
			%>
			
			for(int k = mxg[l][r]; k >= 0; k--)
			{
				int sum = s[r] - s[l - 1] - k * R;
				if(sum >= R && (sum - R) % D == 0)
					f[l][r] = max(f[l][r], (sum - R) / D);
			}
		}
	}
	ans = 0;
	h[0] = 0;
	for(int i = 1; i <= n; i++)
	{
		h[i] = h[i - 1];
		for(int j = 0; j < i; j++)
			h[i] = max(h[i], h[j] + f[j + 1][i]);
		ans = max(ans, h[i]);
	}
	cout << ans << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	solve();
	return 0;
}
```
