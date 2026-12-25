## 思路

由于原问题会被 $k$ 拆分成完全独立的两部分，设 $f_k$ 表示 $\sum^{k}_{i=1} \max(A_1\times a_i,B_1\times b_i)$ 的最小值，$g_k$ 表示 $\sum^{n}_{i=k+1} \max(A_2\times a_i,B_2\times b_i)$ 的最小值，则答案即为 $\min_{k=0}^{n} \{f_k + g_{k+1}\}$。

$f_k$，$g_k$ 的求解方式相同，这里以 $f_k$ 的求解为例（下文中为了方便，用 $A,B$ 表示 $A_1,B_1$）。

一个显然的优化思路是用 $T-A$ 代替 $B$，此时 $f$ 的值仅与 $A$ 有关，考虑快速求解 $A$ 取何值时 $f$ 取到最小值

> 性质一：对于第 $i$ 个数，在 $T \times \frac{b_i}{a_i + b_i} \le A$ 时 $\max(A\times a_i,(T-A)\times b_i) = A\times a_i$，否则 $\max(A\times a_i,(T-A)\times b_i) = (T-A)\times b_i$。
>
> 证明：两个一次函数的合并，易知在交点处取值发生变化。

此时，函数的值可以被写作：

$$f_k = \sum_{i \in [1,k] \wedge T \times \frac{b_i}{a_i + b_i} \le A } a_i \times A + \sum_{i \in [1,k] \wedge A < T \times \frac{b_i}{a_i + b_i}} b_i \times (T - A)$$

不难发现，该函数的图像大致如下（橙色折线），其中 $x$ 轴表示 $A$，$y$ 轴表示 $f_k$，一共 $k$ 条平行于 x 轴的黑色直线，第 $i$ 条直线解析式为 $x = T \times \frac{b_i}{a_i + b_i}$ ：

![](https://pic.imgdb.cn/item/66c359b3d9c307b7e94ee480.png)

> 性质二：上图所示函数一定是一个有最小值的单峰函数，且最值一定在黑色直线和两端取到。
>
> 证明：在相邻两条黑色直线之间，易证函数中 $\sum_{i \in [1,k] \wedge T \times \frac{b_i}{a_i + b_i} \le A } a_i$ 和 $\sum_{i \in [1,k] \wedge A < T \times \frac{b_i}{a_i + b_i}} b_i$ 值一定，将它们分别看做常数 $C,D$，则在相邻两条黑色直线之间 $f_k$ 函数解析式为 $f_k = C \times A + D \times (T - A) = (C - D) \times A + DT$，是一个一次函数。且随着 $A$ 的增大，$C$ 增大，$D$ 减小，即该一次函数的一次项系数从负数逐渐增大至正数，即该函数值先减小后增大。因此该函数一定有最小值，且最值一定在黑色直线和两端取到（一次函数最值的性质）。
>

所以根据以上性质，三分即可求得 $f,g$ 的值，因为要动态插入直线 $x = T \times \frac{b_i}{a_i + b_i}$，使用树状数组或平衡树即可维护。

使用树状数组，$O(n \log^2 n)$，可以通过。

## AC Code


```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
using namespace std;
const int N = 1e5 + 7;
const int inf = 2e9 + 7;
namespace shitmakalmean {
	int n, m, O[N]; double T, f[N], g[N]; pair<double, int> P[N];
	struct Node {double a, b;} c[N];
	struct BIT_array {
		double bit[N];
		inline void add(int x, double c) {for (int i = x; i <= m; i += i & -i) bit[i] += c;}
		inline double ask(int x) {double c = 0; for (int i = x; i; i -= i & -i) c += bit[i]; return c;}
	} A, B;
	inline double clac(int x) {return P[x].first * A.ask(x) + (T - P[x].first) * (B.ask(m) - B.ask(x));}
	signed main() {
		scanf("%d%lf", &n, &T);
		REP(i, 1, n) scanf("%lf%lf", &c[i].a, &c[i].b), P[++m] = {T * c[i].b / (c[i].a + c[i].b), i};
		sort(P + 1, P + m + 1);
		REP(i, 1, n) O[i] = lower_bound(P + 1, P + m + 1, make_pair(T * c[i].b / (c[i].a + c[i].b), i)) - P;
		REP(i, 1, n) {
			A.add(O[i], c[i].a), B.add(O[i], c[i].b);
			int l = 1, r = m; f[i] = inf;
			while (l < r) {
				int mid = (l + r) >> 1;
				if (clac(mid) < clac(mid + 1)) r = mid, f[i] = min(f[i], clac(r));
				else l = mid + 1, f[i] = min(f[i], clac(l));
			}  
			f[i] = clac(l);
		} memset(A.bit, 0, sizeof(A.bit)), memset(B.bit, 0, sizeof(B.bit));
		PER(i, n, 1) {
			A.add(O[i], c[i].a), B.add(O[i], c[i].b);
			int l = 1, r = m; g[i] = inf; 
			while (l < r) {
				int mid = (l + r) >> 1;
				if (clac(mid) < clac(mid + 1)) r = mid, g[i] = min(g[i], clac(r));
				else l = mid + 1, g[i] = min(g[i], clac(l));
			} 
		} 
		double Ans = g[1];
		REP(i, 1, n) Ans = min(Ans, f[i] + g[i + 1]);
		printf("%.2lf\n", Ans);
 		return 0;
	}
}
signed main() {
//	freopen("data_9.in", "r", stdin);
//	freopen("data_9.out", "w", stdout);
	shitmakalmean::main();
	return 0;
}
```
