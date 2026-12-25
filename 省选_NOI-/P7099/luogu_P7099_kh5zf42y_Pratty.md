高斯消元？我不会。

盲猜推导的最清楚的一篇。

令 $f_i$ 表示在 $i$ 位置的期望步数，如果求出了 $f_i$，那答案就迎刃而解了。

令 $x$ 处于 $a,b$ 虫洞的中间位置（根据题目保证，一定存在）。则有：

$$f_x=\frac{1}{2}f_{x-1}+\frac{1}{2}f_{x+1}+1$$

因为两侧概率相等，再加上当前走的这一步。

乘 $2$ 后整理得：

$$(f_{x+1}-f_x)-(f_x-f_{x-1})=-2$$

故：

$$\Delta^2 f_x=-2$$

有通解：二阶差分为常数 $\Rightarrow f(x)$ 是二次函数。

为了方便表示，我们令 $f_x=Ax^2+Bx+C$。

而 $\Delta^2 f_x$ 的值恰好是二次项系数的两倍，考虑证明。

::::info[证明]{open}
有：
$$g(x)=ax^2+bx+c$$
将 $x\rightarrow x-1$ 得：
$$f(x-1)=a(x-1)^2+b(x-1)+c$$
化简得：
$$g(x-1)=ax^2-2ax+a+bx-b+c$$
再将 $x\rightarrow x+1$ 得：
$$g(x+1)=a(x+1)^2+b(x+1)+c$$
化简得：
$$g(x+1)=ax^2+2ax+a+bx+b+c$$
故：
$$g(x)-g(x-1)=2ax-a+b$$
$$g(x+1)-g(x)=2ax+a+b$$
故：
$$[g(x+1)-g(x)]-[g(x)-g(x-1)]=2ax+a+b-(2ax-a+b)=2a$$
证毕。
::::

于是我们得到了二次项系数 $A=1$。

因此：

$$f_x=-x^2+Bx+C$$

我们又知道 $f_a=f_b=0$（因为在虫洞位置的步数就是 $0$），故：

$$-a^2+Ba+C=0$$
$$-b^2+Bb+C=0$$

相减：

$$-(a^2-b^2)+B(a-b)=0$$

得：

$$B=a+b$$

带入求 $C$：

$$C=a^2-Ba=-ab$$

因此：

$$f_x=-x^2+(a+b)x-ab=(x-a)(b-x)$$

推导完毕！

```c++
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll mod = 998244353;
const int N = 5100000;
int t;
int n, q;
ll x[N], y[N];
int now = 1;
ll ans1, ans2, ans3, ans4 = 1e18;
int main() {
	scanf("%d", &t);
	scanf("%d%d", &n, &q);
	for (int i = 1; i <= n; i++) {
		scanf("%lld", &x[i]);
	}
	sort(x + 1, x + n + 1);
	for (int i = 1; i <= q; i++) {
		scanf("%lld", &y[i]);
		while (now < n && x[now] <= y[i]) now++;
		ll ret = (y[i] - x[now - 1]) * (x[now] - y[i]) % mod;
		ans1 ^= ret;
		if (ret & 1) ans2++;
		ans3 = max(ans3, ret);
		ans4 = min(ans4, ret);
	}
	printf("%lld\n%lld\n%lld\n%lld", ans1, ans2, ans3, ans4);
	return 0;
}
```
