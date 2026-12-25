## 基本思路

首先，根据贪心思想，显然，如果要随意抽，就要让相差最大的 CPU 两两配对，这样能够保证通过成组测试。

我们考虑固定左端点，将右端点从左往右移动，一直到得到的结果大于 $k$ 为止，左端点等于右端点，新开一段，最后输出段数。

显然，我们需要一个 check 函数判断这个区间能否通过测试。

check 函数暴力写法很好写，排序，两端相减，平方，判断是否小于等于 $k$ 即可。

```cpp
bool check(int l, int r, int sub)
{
	tn = 0;
	for (int i = l; i <= r; i++)
	{
		tmp[++tn] = a[i];
	}
	sort(tmp + 1, tmp + 1 + tn);
	int sum = 0, cc = 0;
	for (int i = 1; ++cc <= m && i <= tn/2; i++)
	{
		sum += pow(tmp[i] - tmp[tn+1-i], 2);
	}
	return sum <= k;
```

时间复杂度 $O(n^2 \log^2{n})$ 考虑优化。

### 倍增优化主函数

在主函数右端点右移的过程中使用倍增，用一个变量 $t$ 表示区间长度，若当前区间可行，将其乘 2 否则除以 2。

此时时间复杂度 $O(n \log^2{n})$。

### 归并思想优化 check 函数

建立一个变量 $sub$ 表示上一步结束时的位置。在上一步已经将 $[l, sub)$ 排好了序，现在只需要排序 $(sub, r]$ 即可。

子区间全部排好序之后，只需要将区间归并，使得整个区间有序，在使用之前提到的贪心思想计算即可。

时间复杂度 $$O(n \log{n})$$ 可以通过本题。

具体代码可以看下面。

## AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 500010;
int T, n, m, k, a[N];
int tmp[N], b[N];
bool check(int l, int r, int sub)
{	
	// 归并排序优化 nlogn
	
	for (int i = sub; i < r; i++) tmp[i] = a[i];
	sort(tmp + sub, tmp + r);
	
	// 合并区间
	
	int p = l, q = sub, bn = 0;
	while (p < sub && q < r) 
	{
		if (tmp[p] <= tmp[q]) b[bn++] = tmp[p++];
		else b[bn++] = tmp[q++];
	}
	while (p < sub) b[bn++] = tmp[p++];
	while (q < r) b[bn++] = tmp[q++];
	
	int sum = 0;
	for (int i = 0; i < bn && i < m; i++, bn--)
		sum += pow(b[i] - b[bn-1], 2);
	return sum <= k;
}
signed main() 
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);

	cin >> T;
	while (T--)
	{
		cin >> n >> m >> k;
		for (int i = 0; i < n; i++) 
			cin >> a[i];
		
		int l = 0, r = 0, ans = 0;
		while (r < n)
		{
			int t = 1;
			while (t > 0)
			{
				if (r + t <= n && check(l, r + t, r))
				{
					r += t;
					t <<= 1;
					if (r >= n) break;
					for (int i = l; i < r + t; i++)
						tmp[i] = b[i - l];
				}
				else t >>= 1;
			}
			l = r, ans ++;
		}
		cout << ans << '\n';
	}
	return 0;
}
```

拒绝抄袭！
