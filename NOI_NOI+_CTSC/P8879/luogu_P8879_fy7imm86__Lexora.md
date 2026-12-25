## 我的第一道保序回归题
注意到  
$\begin{aligned}
  \sum_{i=1}^{n} b_i(b_i-a_i)&=\sum_{i=1}^n (b_i-\frac{a_i}{2})^2-\frac{a_i^2}{4}
\\&= \sum_{i=1}^n (b_i-\frac{a_i}{2})^2-\sum_{i=1}^n\frac{a_i^2}{4}.
\end{aligned}$

而 $\sum_{i=1}^n\frac{a_i^2}{4}$ 为定值，故只需求 $\sum_{i=1}^n (b_i-\frac{a_i}{2})^2$ 的最小值，这是经典的保序回归问题。  
::::info[一个经典的二次函数结论]
若 $\lbrace b_i\rbrace$ 为常数数列，则 $b_i=\frac{\sum_{i=1}^n a_i}{2n}$ 时所求最小，读者自证不难.  
:::success[那为什么不直接根据结论来做呢？]
此时这里没有要求 $\lbrace b_i\rbrace$ 为常数数列，而是单调不减，即有些位置不必要迁就整体，可以自己满足 $b_i=\frac{a_i}{2}$ 从而获得更优结果.
:::
::::
故考虑将序列划分为若干个子段，其中每个子段的 $b_i=\frac{\sum a_i}{2L}$（$L$ 为某子段长度）单调不减，可用单调栈维护。
具体来说，每次加入一个 $\frac{a_i}{2}$，与栈顶最大平均值比较，若小于栈顶子段平均值，则与其合并为一个新的子段，以此类推直到此子段平均值不小于栈顶子段平均值。

Code：
```
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;
using pid = pair<int, double>;

const int N = 1e6 + 10;

int n, a[N];

pid merge(pid x, pid y) {
	int nlen = x.first + y.first;
	return {nlen, (x.second * x.first + y.second * y.first) / nlen};
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	stack<pid> stc;
	for (int i = 1; i <= n; i++) {
		pid now = {1, 1. * a[i] / 2};
		while (!stc.empty() && stc.top().second > now.second) {
			now = merge(stc.top(), now);
			stc.pop();
		}
		stc.push(now);
	}
	int i = n;
	double ans = 0;
	while (!stc.empty()) {
		pid now = stc.top(); stc.pop();
		int j = i;
		for (; i >= j - now.first + 1; i--) {
			ans += now.second * (now.second - a[i]);
		}
	}
	cout << fixed << setprecision(7) << ans << "\n";
 	return 0;
}
```
