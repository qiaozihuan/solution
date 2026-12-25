我们采用从左往右依次插入数字（确定相对大小）的构造型 DP，但你发现维护连通性很难，于是你先考虑连通块的性质。

我们注意到这些连通块肯定是组成了若干个区间（下标连续），不会出现一个数跳过一个数和另一个数联通的情况。反证即可。

接着考虑每一个连通块中，仅考虑前 $i$ 个元素相对大小的排列值的最大值，注意到其一定是单调递增的，这个更显然，递减的话连通块就会合并，所以你合并连通块就会让一个后缀合并。

由于我们只需要管最终是否全部合并成一个连通块，我们只需要记录第一个连通块的 $\max p$，就可以维护连通性了。

具体的，$dp_{i,j}$ 表示你在确定这个排列前 $i-1$ 个数的相对顺序的情况下，第一个连通块的 $\max p$ 为 $j$，**后续的数字产生的贡献的最大值**。

这个 $dp$ 转移和初状态是平凡的：

$$
dp_{i,j}=\begin{cases}
0 & (i=n+1\land j=n)\\
-\inf & (i=n+1\land j\neq n)\\
\displaystyle\max\left(\max_{k\in[1,j]}\left(dp_{i+1,i} +\left(i-k\right)c_i\right), \max_{k\in[j+1,i]}\left(dp_{i+1,j} +\left(i-k\right)c_i\right)\right) & \text{otherwise}
\end{cases} 
$$

$dp_{2,1}$ 就是答案。

具体来说，最后一个式子枚举的 $k$ 是枚举其相对排名，然后第一个 $\max$ 表示连通块合并的情况，因为你只要和第一个连通块合并了，所有连通块就都合并了，第二个连通块就表示不合并的情况。

接下来，我们注意到 $dp$ 存在单调性，因为你的 $j$ 越大说明你合并的机会越大。

因此，我们可以根据 $c_i$ 的情况来贪心的选择 $k$ 的值，从而得到 2D-0D 的 dp。

$$
dp_{i,j}=\begin{cases}
0 & (i=n+1\land j=n)\\
-\inf & (i=n+1\land j\neq n)\\
dp_{i+1,i}+(i-1)c_i & (c_i>0)\\
  \max\Bigl(dp_{i+1,i}+(i-j)c_i,dp_{i+1,j}\Bigr) & (c_i\le0)
\end{cases}
$$

这个 $dp$ 太特殊了，我们注意到，对于一个 $dp_{i,j}$，这个 $j$ 只会在之后的贡献中出现一次。这个非常显然，对于 $c_i>0$ 的转移，你的式子压根就没有 $j$，对于 $c_i\le 0$ 的转移，出现了一个关于 $j$ 的一次项就转移到 $dp_{i+1,i}$ 了，也和 $j$ 无关了。

那我们大胆猜想，存在 $n$ 个一次函数 $f_i(x)=k_i\times j + b_i(2\le i \le n+1)$，第 $i$ 个函数的定义域是 $[1,i-1]$，然后满足 $dp_{i,j}= k_i\times j + b_i$。

:::info[证明]
考虑归纳证明，对于 $i=n$ 是显然满足的（就俩数），然后假设 $i+1$ 是满足的，如果 $c_{i}>0$，$f_{i}$ 就是一个平行于 $x$ 轴的直线。

如果 $c_i\le 0$ 呢，那么你大力代入你就会得到 $f_i(j)=\max\Bigl(k_{i+1}i + b_{i+1} + (i-j)c_i, k_{i+1}j+b_{i+1}\Bigr)$

考虑这个 $\max$ 中，前者减去后者的值。

$$
\begin{aligned}
&\Bigl(k_{i+1}i + b_{i+1} + (i-j)c_i\Bigr)-(k_{i+1}j+b_{i+1})\\
=&
k_{i+1}i + (i-j)c_i-k_{i+1}j\\
=&k_{i+1}(i-j) + (i-j)c_i\\
=&(i-j)(k_{i+1}+c_i)\\
\end{aligned}
$$

注意到 $i-j>0$，所以究竟哪个大只和 $k_{i+1}+c_i$ 有关，和 $j$ 没有关系。
:::

那这个 2D-0D 的 $dp$ 你就压到了两个 $k_i,b_i$ 上，就不难做了，顺着模拟就能把 $f_2$ 求出来。

输出路径是基本功。


所以你们在构造啥。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n, c[200005], opt[200005];
vector<int> as;
void dfs(int i, int rt) {
	if (i == n + 1) return;
	if (c[i] < 0) {
		if (opt[i]) {
			as.push_back(i);
			dfs(i + 1, rt);
		} else {
			as.push_back(rt);
			dfs(i + 1, i);
		}
	} else {
		as.push_back(1);
		dfs(i + 1, i);
	}
}

#define gdp(x) x*K+B
signed main() {
	cin >> n;
	for (int i = 1; i <= n; ++i) cin >> c[i];
	if (n == 1) {
		cout << "0\n1\n";
		return 0;
	}
	int K = 0, B = 0;
	if (c[n] < 0) {
		K = -c[n];
		B = n * c[n];
	} else {
		K = 0;
		B = 0 + (n - 1) * c[n];
	}
	for (int i = n - 1; i >= 2; --i) {
		if (c[i] < 0) {
			if (gdp(i) + (i - 1) * c[i] < gdp(1)) {
				opt[i] = 1;
				continue;
			}
			B = gdp(i) + i * c[i];
			K = -c[i];
		} else {
			int ans = gdp(i) + (i - 1) * c[i];
			K = 0;
			B = ans;
		}
	}
	cout << K + B << "\n";
	opt[1] = 1;
	as.push_back(1);
	dfs(2, 1);
	// 把相对顺序下的 as 转化成正常排列输出即可，具体来说倒序枚举，用权值线段树/树状数组二分找到当前第 as_i 个未使用的数并删除，找到的这个数就是当前位置的实际答案
}
```
