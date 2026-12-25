搞个不一样的做法。

容易发现区间 $[l,r]$ 的贡献是:

$$a^{b(r-l)}\left(\sum_{i=l}^rw_i\right)\left(\prod_{i=l}^rp_i\right)\left(1-p_{l-1}\right)\left(1-p_{r+1}\right)$$

证明的话考虑区间 $[l,r]$ 为极大的概率然后乘上他的贡献，不难写出答案就是:

$$\sum_{1\le l\le r\le n}a^{b(r-l)}\left(\sum_{i=l}^rw_i\right)\left(\prod_{i=l}^rp_i\right)\left(1-p_{l-1}\right)\left(1-p_{r+1}\right)$$

把里面的 $w_i$ 提出来就是:

$$\sum_{i=1}^nw_i\sum_{1\le l\le i\le r\le n} a^{b(r-l)}\left(\prod_{j=l}^rp_j\right)\left(1-p_{l-1}\right)\left(1-p_{r+1}\right)$$

然后发现 $[l,i)$ 和 $(i,r]$ 的贡献独立，于是接着提出来：

$$\sum_{i=1}^n\frac{w_i}{p_i}\left(\sum_{1\le l\le i}a^{b(i-l)}\left(\prod_{j=l}^ip_j\right)\left(1-p_{l-1}\right)\right)\left(\sum_{i\le r\le n} a^{b(r-i)}\left(\prod_{j=i}^rp_j\right)\left(1-p_{r+1}\right)\right)$$

用前后缀和分别维护两坨东西，然后就做完了。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。

~~~cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long i64;

const int maxn = 100005;

int n, w[maxn];

double a, b, m, ans, p[maxn], pre[maxn], suf[maxn];

int main()
{
	scanf("%d%lf%lf", &n, &a, &b);
	m = pow(a, b);
	for (int i = 1; i <= n; ++i)
		scanf("%d", w + i);
	for (int i = 1; i <= n; ++i)
		scanf("%lf", p + i);
	for (int i = 1; i <= n; ++i)
		pre[i] = (pre[i - 1] * m + (1 - p[i - 1])) * p[i];
	for (int i = n; i >= 1; --i)
		suf[i] = (suf[i + 1] * m + (1 - p[i + 1])) * p[i];
	for (int i = 1; i <= n; ++i)
		ans += w[i] * pre[i] * suf[i] / p[i];
	printf("%.3lf\n", ans);
	return 0;
}
~~~
