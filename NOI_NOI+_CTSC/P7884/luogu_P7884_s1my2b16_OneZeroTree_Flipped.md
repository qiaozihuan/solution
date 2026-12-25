# Solution
## 闲话
题解区里面有一个用埃氏筛打表过去的老大哥我也不知道 TA 是怎么写出这么恐怖的代码的。

::::warning[这里有一个很大的笑点]
千万不要尝试用 $\frac{n}{\ln n}$ 去乱搞，虽然说这是数学家推算出来的玩意，但是对于此题就是这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/g05gpurz.webp)
::::

我本人是卡了好几次，最后在[大佬的题解](https://www.luogu.com.cn/article/m2yosfsr)的帮助下才过的，然后进入正题。
## 算法本身
ML 这东西用于在亚线性时间内计算 $\pi(n)$，定义自己去题目里面看。当 $n \le 10^{13}$ 时，线性以及埃筛（某个乱搞的就当我没说）甚至是 Min_25 筛都会 T 或者 M 掉，但是 ML 给了数学家一个（似乎没啥用的）希望：这东西可将单次查询的时间复杂度强行压缩到 $O(\frac{n^{2/3}}{\log n})$，空间复杂度 $O(n^{2/3})$ 甚至更低。

它建立在 Legendre 公式（以下简称 **L 公式**）之上，定义 $\varphi(x,s)$ 为 $1\sim x$ 中不被前 $s$ 个质数 $p_1, p_2, \dots, p_s$ 整除的数的个数，令 $a = \pi(n^{1/3})$，则有以下的简洁优雅（？）的公式：
$$
\pi(n) = \varphi(n, a) + a - 1.
$$
直接大力出奇迹 $\varphi(n, a)$ 会 M、T、R、W 掉（[踩过的已经挖平了的坑](https://www.luogu.com.cn/record/303897787)）。ML 的改进在于把未被前 $a$ 个质数卡掉的非质数揪出来单独处理：**这些合数的最小质因子肯定是大于 $p_a$ 的**，所以只可以是两个大于 $p_a$ 的质数之积。把这类数的奉献踢掉后，只需对“删去最小质因子”后的数递归调用原函数，于是就有了以下这个更加简洁优雅的公事：
$$
\pi(n) = \varphi(n, a) + a - 1 - \sum_{i=a+1}^{p_i^2 \le n} \Bigl( \pi(n/p_i) - i + 1 \Bigr).
$$
（我）注意到右端的玩意只涉及 $n/p_i \le n^{2/3}$ 的 $\pi$ 值，然后 M 和 T 的问题就解决了。

计算 $\varphi(x,s)$ 时利用转移公式：
$$
\varphi(x, s) = \varphi(x, s-1) - \varphi(x/p_s, s-1).
$$
当 $x$ 较小且 $s$ 较小时，直接抓预处理的 $\varphi$ 表；然而当 $p_s^2 \ge x$ 时，还存活的数只能是 $1$ 或者大于 $p_s$ 的质数，于是立即 cut。这是 ML 在这个题的数据范围的规模（$10^{13}$）下保持不被 C 飞的剪枝。

## 正确性证明

### L 公式基础项

因为 $a = \pi(n^{1/3})$。由 $\varphi(n, a)$ 的定义，它计数的是 $1 \sim n$ 中最小质因子大于 $p_a$ 的数。这些数包括：

- $1$ 这个变异体（这是一个很大的坑点，没上过小学二年级的需要注意）；
- 大于 $p_a$ 的质数；
- 最小质因子大于 $p_a$ 的合数。

如果把合数踹开，个数为 $1 + (\pi(n) - a)$。ML 公式把这部分拆成“$\varphi(n,a)$ 减去最小质因子大于 $p_a$ 的合数”，设 $mlr$ 为最小质因子 $>p_a$ 的合数个数，可得以下柿子：
$$
\pi(n) = \varphi(n,a) + a - 1 + mlr
$$
易得上面的修正和式。

### $\varphi$ 的剪枝

当 $p_s^2 \ge x$ 时，若某个数 $y \le x$ 不被前 $s$ 个质数整除且 $y > 1$，则 $y$ 的最小质因子大于 $p_s$。若 $y$ 是合数，则 $y \ge p_{s+1}^2 > p_s^2 \ge x$，卡了。所以 $y$ 只能是质数，So：
$$
\varphi(x,s)=1+(\pi(x)-s) = \pi(x)-s+1
$$

### 复杂度
预处理筛到 $N \approx 8 \times 10^6$，$\varphi$ 的二维表预处理到 $x \le 5 \times 10^5$，$s \le 50$。递归中当 $p_s^2 \ge x$ 时直接抓表或调用 $\pi(x)$ 终止。主递归的修正循环只遍历 $p_i \le n^{1/2}$ 的质数，每个递归调用的参数严格小于 $n$ 且下降很快。在 $10^{13}$ 的范围下，状态数与运算量均在亚线性范围内，实际运行时间在 100ms 量级（但是实际上跑了 3 秒多），空间约 100MB，远低于题目限制。

## ACのCode
::::success[AC]
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
const int N = 8e6 + 10;
const int MI = 500005;
const int MJ = 50;
const int MAXP = 600000;
bool ip[N];
int p[MAXP], g[N];
int cnt = 0;
static int f[MI][MJ];
void iss() {
	ip[0] = ip[1] = true;
	for (int i = 2; i < N; ++i) {
		if (!ip[i]) p[++cnt] = i;
		for (int j = 1; j <= cnt && (i64)i * p[j] < N; ++j) {
			ip[i * p[j]] = true;
			if (i % p[j] == 0) break;
		}
	}
	for (int i = 1; i < N; ++i) g[i] = g[i - 1] + (!ip[i]);
	for (int i = 1; i < MI; ++i) f[i][0] = i;
	for (int j = 1; j < MJ; ++j) {
		for (int i = 1; i < MI; ++i) {
			f[i][j] = f[i][j - 1] - f[i / p[j]][j - 1];
		}
	}
}
i64 ml(i64 n);
i64 dp(i64 x, int s) {
	if (x < MI && s < MJ) return f[x][s];
	if (!x || !s) return x;
	if ((i64)p[s] * p[s] >= x) {
		if (x < N) {
			return (x >= p[s]) ? (i64)g[x] - s + 1 : (x >= 1 ? 1 : 0);
		} else {
			return (x >= p[s]) ? ml(x) - s + 1 : (x >= 1 ? 1 : 0);
		}
	}
	return dp(x, s - 1) - dp(x / p[s], s - 1);
}
i64 ml(i64 n) {
	if (n < N) return g[n];
	i64 sn = cbrt((long double)n);
	while ((i64)(sn + 1) * (sn + 1) * (sn + 1) <= n) ++sn;
	while ((i64)sn * sn * sn > n) --sn;
	int s = g[sn];
	i64 res = dp(n, s) + s - 1;
	for (int i = s + 1; (i64)p[i] * p[i] <= n; ++i) {
		res -= ml(n / p[i]) - i + 1;
	}
	return res;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	iss();
	i64 n;
	if (cin >> n) {
		cout << ml(n) << endl;
	}
	return 0;
}
```
::::

::::info[AI 使用说明]
复杂度证明那里由 deepseek 做出的分析，链接在此：https://chat.deepseek.com/share/3wxitx4ou17qiq7zmg
::::
