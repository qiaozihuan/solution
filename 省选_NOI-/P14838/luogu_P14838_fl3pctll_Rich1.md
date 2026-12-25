## 题意

$T(1 \le T \le 10^6)$ 组询问，能否构造序列长为 $n(1 \le n \le 10^6)$ 的序列 $a$，使得序列存在 $m(1 \le m \le 2^{62} - 1)$ 并且 $\displaystyle \prod_{i = 1}^n (a_i + a_{i + 1}) = 2^{2k + 1}( a_{n + 1} = a_1)$。

## 思路

很巧妙的思维题。

首先观察到这是**环状**排列的一组数，并且任意一个 $a_i + a_{i + 1} = 2^k$。刚开始确实无从下手，我们手模一个三个数的例子：

令 $\displaystyle D = \prod_{i = 1}^n (a_i + a_{i + 1})$。

### 手模

> 对于 $y, x, z$，我们假设 $x$ 是它们三个中最大的。那么可以得到 $x + y = 2^a, x + z = 2^b, y + z = 2^c$。
>
> $\because 0 < y \le x, \therefore x < x + y \le 2x, \therefore x < 2^a \le 2x, \therefore 2^{a - 1} \le x < 2^a$。
>
> 发现 $a$ 是**唯一的**，所以说 $y$ 是唯一的。发现 $x + z = 2^b$ 和 $x + y = 2^a$ 一模一样，那么 $a = b, y = z = 2^a - x \le x$。
>
> 此时 $D = 2^{2a + c}$，只需要判断 $y + z$ 是否能表示成 $2^c$ 并且 $c$ 是个奇数。
>
> 如果中间的数不是最大的呢？因为是环状排列，轮转一下即可。

### 我们应该发现什么？

- $x$ 的两边相等，可以把三个数**压缩成一个数**（就是 $y$ 或 $z$），让这个数变成新的 $x$。于是就可以**递归**处理了。
- 压缩的三个数内部贡献为 $2^{2a}$，对 $D$ 上 $2$ 的指数的奇偶性没有变化。
- 压缩成的新数不比原来的数大，如果套上递归，那么 $x$ **单调不降**。

递归处理，因为每次减少两个点，所以最后有可能剩一个或两个点，即 $n$ 是奇数或偶数的情况。

> ① $n$ 为偶数，即最后剩两个。令它们的值为 $x, y$。
>
> 首先 $x + y = 2^k$，$D = (x + y)^2 = 2^{2k}$，**一定不符合题意**。
>
> ② $n$ 为奇数，即最后剩一个。令它为 $x$。
>
> $D = 2x$。那么只需要 $x = 2^{2k}$ 即可。

此时可以写出代码：

:::error[code]
```cpp line-numbers
// [THUPC 2026 初赛] 序列
#include <bits/stdc++.h>
using std::cin; using std::cout;
using ll = long long;
int n; ll m;
void YES() { cout << "YES\n"; }
void NO() { cout << "NO\n"; }
void Solve() {
	cin >> n >> m;
	if (n % 2 == 0) { NO(); return; }
	for (int i = n; i > 1; i -= 2) {
		ll tmp;
		for (int j = 62; j >= 0; --j) {
			if (m & (1ll << j)) {
				tmp = (1ll << (j + 1));
				break;
			}
		}
		m = tmp - m;
		if (__builtin_popcountll(m) == 1) {
			YES();
			return;
		}
	}
	NO();
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int T; cin >> T;
	while (T--) Solve();
	return 0;
}
```
:::

交上去发现没有小数据😅😅😅，~~喜提 0 分的好成绩~~。这篇代码时间复杂度 $O(Tn \log m)$，是不能接受的。

我们还发现了啥？压缩成的新数不比原来的数大，如果套上递归，那么 $x$ 单调不降。

那 $x$ 什么时候变小，什么时候不变小呢（$2^{a - 1} \le x < 2^a, x' = 2^a - x$）？

很明显，只有 $x = 2^{a - 1}$ 的时候，$x' = x$。否则 $x' < x$，且此时 $x'$ 对比 $x$，$x'$ 的 $x$ 最高位一定是 0 。最多变化 $O(\log m)$ 次。

整理一下：

- $n$ 为偶数，不符合题意。
- $n$ 为奇数，一直执行 $x' = 2^a - x$，如果最后 $x' = 2^{2k}$，就符合题意，否则不符合。

等等！如果 $n$ 太小，没有足够的步数使得 $m$ 最后变为 $2^{2k}$，这个情况是不是没考虑？

设步数为 $tot$，因为一次少两个，最后剩一个，所以只需要 $tot \times 2 + 1 \le n$ 即可。

重新整理：

- $n$ 为偶数，不符合题意。
- $n$ 为奇数，一直执行 $x' = 2^a - x$，如果最后 $x' = 2^{2k}$ 并且 $tot \times 2 + 1 \le n$，就符合题意，否则不符合。

:::success[code]
```cpp line-numbers
// [THUPC 2026 初赛] 序列
#include <bits/stdc++.h>
using std::cin; using std::cout;
using ll = long long;
int n; ll m;
void YES() { cout << "YES\n"; }
void NO() { cout << "NO\n"; }
void Solve() {
	cin >> n >> m;
	if (n % 2 == 0) { NO(); return; }
	int tot = 0;
	for (int j = 62; j >= 0; --j) {
		if (m == (1ll << j)) {
			if (j % 2 == 0 && tot * 2 + 1 <= n) YES();
			else NO();
			return;
		}
		if (m & (1ll << j))
			m = (1ll << (j + 1)) - m, ++tot;
	}
	NO();
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int T; cin >> T;
	while (T--) Solve();
	return 0;
}
```
:::
