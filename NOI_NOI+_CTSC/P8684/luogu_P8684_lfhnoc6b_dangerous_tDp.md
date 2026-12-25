$upd.2026.2.20$ 修复了代码的一点错误（感谢 mainshape）。

绝世好题。

我们发现这个灵能传递的过程很像一个前缀和的形式，所以我们把灵能传递前后的前缀和数组 $s$ 和 $s'$ 代进去得到：

$$s'_{i - 1} = s_{i - 1} + a_i = s_i$$

$$s'_i = s'_{i - 1} - a_i = s_i - a_i = s_{i - 1}$$

$$s'_{i + 1} = s'_i + a_{i + 1} + a_i = s_{i - 1} + a_{i + 1} + a_i = s_{i + 1}$$

也就是说，一次对武士 $i$ （$i \in [2, n - 1]$）的灵能传递就相当于交换 $s_i$ 和 $s_{i - 1}$，而最后要使得 $\max \limits _ {i = 1} ^ n |a_i| = \max \limits _ {i = 1} ^ n |s_i - s_{i - 1}|$ 最小，就相当于对 $s_i$ （由 $a_i$ 的 $i \in [2, n - 1]$ 得到 $s_i$ 的 $i \in [1, n - 1]$）进行任意排列使得其相邻两项的差的绝对值最小，显然其中 $s_0 = 0$。

把 $s$ 放到平面直角坐标系上，变成 $n + 1$ 个点（$S_0(0, 0)，S_1(1, s_1) ... S_n(n, s_n)$），顺次连接变成一条关于 $s$ 的函数，那么上述问题就等同于让 $s$ 的函数图像尽可能地平滑。

这里我们只讨论 $s_0 \le s_n$ 的情况，反之同理。

首先我们记 $s$ 中最值的下标分别为 $maxp$（max_peak） 和 $minp$（min_peak），那么我们应按怎样的顺序安置 $S_{maxp}$ 和 $S_{minp}$ 呢？$S_0，S_{minp}，S_{maxp}，S_n$ 还是 $S_0，S_{maxp}，S_{minp}，S_n$？

显然是前者，因为 $s_0 - s_{minp} \le s_n - s_{minp}$ 和 $s_{maxp} - s_n \le s_{maxp} - s_0$ 是恒成立的，这也意味着 $\max(s_0 - s_{minp}, s_{maxp} - s_n) \le \max(s_n - s_{minp}, s_{maxp} - s_0)$ 成立，那么面对这两段图像，我们应选择较小的极差来让其更为平滑。

也就是说，先从 $S_0$ 到 $S_{minp}$，再从 $S_{minp}$ 到 $S_{maxp}$ 最后到 $S_n$，我们接下来分别考虑如何让其更为平滑。

显然这三段都是单调的，整体来看其余点的分布似乎很难下手，所以我们考虑在 $[S_{minp}, S_{maxp}]$ 中选择一点 $S_{mid}$ 来将 $[S_0, S_n]$ 分为 $[S_0, S_{mid}]$ 和 $[S_{mid + 1}, S_n]$ 两个单峰函数。

为了让处理更简单，我们将 $mid$ 的值取为满足 $s_{mid} < s_0$ 的最大的 $mid$。

那么最后就很方便了，我们把这两段中的点分别均匀分布再统计最大相邻差的绝对值就是答案。也即从两边的端点开始用两个变量记录当前函数最值，每次把点加到值最接近的一边并更新最值即可。

so the code：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int t, n, a[300010];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> t;
	while (t -- && cin >> n){
		for (int i = 1; i <= n && cin >> a[i]; i ++)a[i] += a[i - 1];//前缀和
		sort(a + 1, a + n);
		if (a[0] > a[n])swap(a[0], a[n]);
		int mid = lower_bound(a + 1, a + n, a[0]) - a, l = a[0], r = a[mid], ans = 0;
		for (int i = mid - 1; i > 0; i --)//平滑的下凸（这里 l 和 r 记录最小值）
			if (l >= r)ans = max(ans, l - a[i]), l = a[i];//选取最接近的点
			else ans = max(ans, r - a[i]), r = a[i];
		ans = max(ans, abs(l - r)), l = a[mid], r = a[n];
		for (int i = mid + 1; i < n; i ++)//平滑的上凸（这里 l 和 r 记录最大值）
			if (l <= r)ans = max(ans, a[i] - l), l = a[i];
			else ans = max(ans, a[i] - r), r = a[i];
		cout << max(ans, abs(l - r)) << '\n';
	}
	return 0;
}
```
