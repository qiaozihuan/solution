一道 IDA* 的经典题目。
### 0 pts
考虑进行 DFS。设 $\frac{a}{b}=\sum _{i=1}^p a_i (2 \le i)$，由于 $a_i$ 单调递增，所以可以每次调用 DFS 函数时将 $\frac{a}{b}$ 减去 $\frac{1}{i}$，直到 $\frac{a}{b} = 0$，即 $a=0$。

但这样操作的时间复杂度过高，对于 $\frac{2}{3}$ 这样的小数据都会超时，因此考虑引入 IDDFS。

在 DFS 中引入一个递归深度变量 $\text{limit}$，并在主函数中进行多次 DFS，每次将 $\text{limit}$ 的值加一，直到搜索到合法的答案为止（在本题中指搜索到至少一组 $a_i$）。下面是形式化代码：
```cpp
void dfs(int lim, /* 你想传入的参数 */) {
    if (lim == 0) {
        // 记录答案
        return;
    }
    for (int i = preans + 1; i <= maxans; i++) {
        if (ok(i)) dfs(lim - 1, /* 更新后的答案 */);
    }
}
```
但这样仍然会超时，因此我们需要一些针对这道题的优化。
### hacked 100 pts
1. 输出递归的中间结果就会发现，代码在递归树的最后一层进行了大量无意义的递归，这使得复杂度远超允许范围。因此考虑当 $\text{lim}=1$ 时直接判断答案是否合法。因为当 $\text{lim}=0$ 时 $x=0$，所以当 $\text{lim}=1$ 时应有 $x=1,y\in [2, 10^7]$。
2. 每次递归时，由于 $i$ 过大会导致答案不可能算出，因此每次循环 $i$ 不必一定循环到 $10^7$。因为接下来有 $\text{lim}$ 个分数等待被当前状态的 $\frac{a}{b}$ 减去，因此当 $\text{lim} \times \frac{1}{i} \ge \frac{a}{b}$ 时可退出循环。
3. $\frac{1}{a_i} > \frac{x}{y}$，其中 $x$ 和 $y$ 表示 $\frac{x}{y}=\frac{a}{b}-\sum a_{visited}$。
```cpp
void dfs(int lim, int x, int y, int lb) {
	if (lim == 1) {
		if (x == 1 && lb < y && y < flag) {
			for (int i = 1; i < v.size(); i++) {
				ans[i] = v[i];
			}
			ans[ans.size() - 1] = y;
			flag = y;
		}
		return;
	}
	for (int i = max(y / x, lb) + 1; i <= 1e7 && lim * y >= i * x; i++) {
		v.push_back(i);
		int tmpx = i * x - y, tmpy = i * y, tmp = __gcd(tmpx, tmpy);
		dfs(lim - 1, tmpx / tmp, tmpy / tmp, i);
		v.pop_back();
	}
}
```
### 100 Accepted
这时需要一些数学技巧。

对于 $\text{lim}=2$ 时，可以对其列不定方程 $x\times k=p+q$，$y\times k=pq$，其中 $p$ 和 $q$ 表示剩下的两个分数为 $\frac{1}{p}$，$\frac{1}{q}$。于是得到剩下的两个分数。注意方程由两不同实根当且仅当 $\Delta > 0$。类似的，有 $k \le \frac{2 \times b_{\text{max}}}{x}$。

参考 IDDFS，也可以在主函数中对 $b_{\text{max}}$ 进行类似的操作。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int a, b, v[100010], ans[100010], ptr = 1;
int flag = 0x7f7f7f7f, maxb;
void dfs(int lim, int x, int y, int lb) {
	if (lim == 1) {
		if (x == 1 && lb < y && y < flag) {
			for (int i = 1; i < ptr; i++) {
				ans[i] = v[i];
			}
			ans[ptr] = y;
			flag = y;
		}
		return;
	}
	if (lim == 2) {
		for (int k = 4 * y / x / x + 1; k <= min(2 * maxb / x, maxb * (maxb - 1) / b); k++) {
			int tmp = sqrt(x * x * k * k - 4 * y * k);
			if (tmp * tmp == x * x * k * k - 4 * y * k) {
				if ((x * k + tmp) & 1) continue;
				int tmpx = (x * k - tmp) / 2, tmpy = (x * k + tmp) / 2;
				v[ptr++] = tmpx;
				dfs(1, 1, tmpy, tmpx);
				v[--ptr] = 0;
			}
		}
		return;
	}
	if (lim * y < x * (lb + 1)) return;
	for (int i = max(y / x, lb) + 1; i <= maxb && lim * y > i * x; i++) {
		v[ptr++] = i;
		int tmpx = i * x - y, tmpy = i * y, tmp = __gcd(tmpx, tmpy);
		dfs(lim - 1, tmpx / tmp, tmpy / tmp, i);
		v[--ptr] = 0;
	}
}
signed main() {
	scanf("%lld%lld", &a, &b);
	int gcd = __gcd(a, b);
	a /= gcd; b /= gcd;
	for (int i = 1; i < 100000; i++) {
		maxb = 1000;
		while (maxb <= 10000000) {
			dfs(i, a, b, 1);
			if (flag != 0x7f7f7f7f) {
				for (int j = 1; j <= i; j++) {
					printf("%lld ", ans[j]);
				}
				return 0;
			}
			maxb *= 10;
		}
	}
	return 0;
}
```
