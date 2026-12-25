> [原题](https://www.luogu.com.cn/problem/P7207)
>
> - **本题下标从 0 开始**。
> - 构造一个 $\{m,m+1,\cdots,m+n-1\}$ 的排列 $p$，使得 $i\mathop{\text{and}}p_i=i$（$i=0,1,\cdots,n-1$，$\text{and}$ 表示按位与）。
> - $m+n\leq10^6$。

这有紫？这有紫？这有紫？简单构造。

考虑看到位运算，显然就是拆位。拆位之后，原条件即要求 $i$ 在二进制下某一位为 $1$ 蕴含 $p_i$ 在二进制下这一位为 $1$。我们申明以下两个命题，证明显然，之后要用。

**命题 1.** $\{0,1,\cdots,n\}$ 中的奇数不多于 $\{m,m+1,\cdots,m+n-1\}$ 中的奇数，其中，奇数数量相等当且仅当 $2\nmid n$ 与 $2\nmid m$ 中有一个 **不成立**，否则后者多一个奇数。

**命题 2.** $\left\lfloor\dfrac{k}{2}\right\rfloor+1=\left\lfloor\dfrac{k+2}{2}\right\rfloor$。

这两个命题便于我们将 $\{m,m+1,\cdots,m+n-1\}$ 按奇偶性划分为长度为 $\left\lceil\dfrac{n}{2}\right\rceil$ 与 $\left\lfloor\dfrac{n}{2}\right\rfloor$ 的两个部分（称为 $A$ 和 $B$），其中后半部分都是奇数（为的是方便与下午的 $S$ 和 $T$ 进行配对以满足条件）。

依 **命题 1**，先考虑 $\{0,1,\cdots,n\}$ 中的奇数与 $\{m,m+1,\cdots,m+n-1\}$ 中的奇数数量相等的情况。此时，我们同样也可以将 $\{0,1,\cdots,n\}$ 划分为长度为 $\left\lceil\dfrac{n}{2}\right\rceil$ 的偶数部分与 $\left\lfloor\dfrac{n}{2}\right\rfloor$ 的奇数部分（称为 $S$ 和 $T$）。此时由 **命题 2** 可知，这两部分除以二向下取整的部分都是连续数列，且因为 $\lfloor0\rfloor=\left\lfloor\dfrac{1}{2}\right\rfloor=0$，序列的首项均为 $0$。同时，$\{m,m+1,\cdots,m+n-1\}$ 划分成的两个序列 $A$ 与 $B$ 除以二向下取整后也自然是两个连续数列，问题转换为对 $S,A$ 与 $T,B$ 除以二向下取整后解决，所以我们将问题的规模减半了。

若 $\{m,m+1,\cdots,m+n-1\}$ 中的奇数数量比 $\{0,1,\cdots,n\}$ 中的奇数数量多了一个，这时我们不得不将一个奇数投入 $A$ 中了。由 **命题 1** 可知 $2\nmid m$，可以猜测这个奇数就是 $m$。实际上，$\left\lfloor\dfrac{m}{2}\right\rfloor+1=\left\lfloor\dfrac{m+1}{2}\right\rfloor$，所以将 $m$ 投入 $A$ 中后，$A$ 的元素除以二向下取整后也形成了一个连续数列。于是问题的规模也减半了。

一开始做的时候，差点在上一个步骤卡死了 /kk（因为考虑了最后一个奇数）。

最终的时间满足递推式 $T(n)=T\left(\dfrac{n}{2}\right)+\mathcal O(n)$，解得 $T(n)=\mathcal O(n\log n)$。不太清楚 $\mathcal O(n)$ 是怎么做的。注意这种做法的时间复杂度与 $m$ 无关。

代码使用了 `vector` 实现，可能相对于数组更加直观一点。

说实话，这题代码真的短！


```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m;
vector <int> work (int n, int m) {
	vector <int> ans;
	ans.resize (n);
	if (n == 1) {
		ans[0] = m;
		return ans;
	}
	vector <int> ans1, ans2;
	// 下面两个调用的 m 分别是 A, B 中第一个数除以二下取整的结果
	// 可能需要稍微注意点细节
	// 如果看不懂，下面两行代码等价于：
	// if (n & 1) {
	// 	if (m & 1) {
	// 		ans1 = work ((n + 1) >> 1, m >> 1);
	// 		ans2 = work (n >> 1, (m >> 1) + 1);
	// 	} else {
	// 		ans1 = work ((n + 1) >> 1, m >> 1);
	// 		ans2 = work (n >> 1, m >> 1);
	// 	}
	// } else {
	// 	if (m & 1) {
	// 		ans1 = work ((n + 1) >> 1, (m >> 1) + 1);
	// 		ans2 = work (n >> 1, m >> 1);
	// 	} else {
	// 		ans1 = work ((n + 1) >> 1, m >> 1);
	// 		ans2 = work (n >> 1, m >> 1);
	// 	}
	// }
	ans1 = work ((n + 1) >> 1, (m >> 1) + (1 - (n & 1)) * (m & 1));
	ans2 = work (n >> 1, (m >> 1) + (n & 1) * (m & 1));
	for (int i = 0; i < (n + 1) >> 1; i++) { // 合并下标在集合 S 中的部分
		if (ans1[i] == m >> 1) { // 这是 n 与 m 都为奇数时的特判，将 m 归入 A 中
			ans[i << 1] = m;
		} else { // 否则，A 中的元素就是偶数，普通合并即可
			ans[i << 1] = ans1[i] << 1;
		}
	}
	for (int i = 0; i < n >> 1; i++) { // 合并下标在集合 T 中的部分
		ans[i << 1 | 1] = ans2[i] << 1 | 1;
	}
	return ans;
}
int main () {
	scanf ("%d%d", &n, &m);
	vector <int> ans = work (n, m);
	for (int i = 0; i < n; i++) {
		printf ("%d %d\n", i, ans[i]);
	}
	return 0;
}
```
