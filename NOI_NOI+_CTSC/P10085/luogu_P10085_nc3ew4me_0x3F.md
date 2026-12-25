对一个点操作，那么它和它周围的 $4$ 个点都反转颜色。

![](https://s11.ax1x.com/2024/01/22/pFZnj78.png)

如果我们对这个点和周围的 $4$ 个点都操作一遍呢？

![](https://s11.ax1x.com/2024/01/22/pFZnX0f.png)

我们发现，这个图形变大了！

此时，我们按照格子的 $x,y$ 坐标的奇偶性，把整张图分为 $4$ 个部分，分别求出这 $4$ 张图中，哪些位置需要操作。

然后把这些要操作的点在原图中的四周的点也操作一次，重复操作需要抵消。

边界情况是 $n=1$ 时，对周围 $4$ 个点的操作相互抵消，所以返回自身即可。

可以递归，但是逆推实现起来更简单，时间复杂度为 $\mathcal{O}(n4^n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, N, ans;
bool arr[2100][2100], brr[2100][2100];
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	N = (1 << n) - 1;
	for (int i = 0; i <= N; i++) {
		for (int j = 0; j <= N; j++) {
			cin >> arr[i][j];
		}
	}
	for (int t = n-2; t >= 0; t--) {
		int W = (1 << t);
		memset(brr, 0, sizeof(brr));
		for (int i = 0; i <= N; i++) {
			for (int j = 0; j <= N; j++) {
				brr[i][j] ^= arr[i][j];
				brr[(i+W)&N][j] ^= arr[i][j];
				brr[(i-W)&N][j] ^= arr[i][j];
				brr[i][(j+W)&N] ^= arr[i][j];
				brr[i][(j-W)&N] ^= arr[i][j];
			}
		}
		memcpy(arr, brr, sizeof(brr));
	}
	for (int i = 0; i <= N; i++) {
		for (int j = 0; j <= N; j++) {
			ans += arr[i][j];
		}
	}
	cout << ans << '\n';
	for (int i = 0; i <= N; i++) {
		for (int j = 0; j <= N; j++) {
			if (arr[i][j]) cout << i << ' ' << j << '\n';
		}
	}
	cout << flush;
	return 0;
}
```
