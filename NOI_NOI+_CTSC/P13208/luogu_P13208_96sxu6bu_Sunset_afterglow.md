~你说的对，但是看错题了继续推，然后对了。~  
*注意 $R$ 是计算过后的 $\frac{R}{10^6}$。
## 引理 1
**如果可以看见圆上点，必然可以看见圆心**。
![](https://cdn.luogu.com.cn/upload/image_hosting/6f3iup89.webp)
这个东西是斜对角对称的（可能不准确，应该是轴对称两次后重叠）。
![](https://cdn.luogu.com.cn/upload/image_hosting/90k23008.webp)
那么如果在中间有一个圆挡住了视线那么根据光路可逆（？）必然在另一边挡住另一边视线，如果两个圆挡住的斜率不完全覆盖可使用斜率，那么过圆心的直线斜率必然在未被挡住的斜率中，显然。
## 解法
我们发现，可以把整个美术馆重新编号从从 $0$ 到 $n-1$，如果可以看见 $(a, b)$ 上的同学，必然直线 $y=\frac{b}{a}x$ 不存在与其他圆的交点，正确性见引理 1。是否有交可以转成：$(0, 0)$ 到 $(a, b)$ 构成的矩阵中所有点的到直线距离的最小值大于 $R$，可能有点抽象，但是自己认真看一下就懂了，可以将条件转化成：$\min \frac{|\frac{b}{a}c - d|}{\sqrt{\frac{b^2}{a^2} + 1}} \le R - eps$。

在进行完转换后得出答案公式：

$$ans = \sum_{a = 1}^n\sum_{b=1}^n [\min \frac{| \frac{b}{a}c - d|}{\sqrt{\frac{b^2}{a^2} + 1}} \le R - eps][a\perp b]$$

看见 $[a \perp b]$ 很可以莫反，转成：

$$\sum_{d=1}^n \mu (d) \sum_{a=1}^{\lfloor\frac{n}{d}\rfloor} \lfloor\min(\frac{n}{d}, \sqrt{\max(\frac{1}{R^2 d^2} - a^2 - eps, 0)})\rfloor$$

调和级数我们获得了 $O(n\log n)$ 的做法，10 分可还行。

注意到后面根号下的这坨东西在变成 0 后毫无意义，考虑获取可行范围，发现 $R \in [10^{-6}, 0.5)$，所以 $aRd \le 1$，直接枚举依旧调和级数大概是 $O(k\log k)$ 其中 $k=\min(n, 10^6)$。

不是这种东西怎么卡精度啊，如果你也被卡了，可以参考一下我的 eps 和 R 的取值。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int NT = 1e6 + 5;
int T, n, r, d, a, res, Cnt, ans, CCC, mu[NT], pri[NT];
bool is[NT];
const long double eps = 1e-7;
long double R;
inline void solve() {
  cin >> n >> R;
  -- n;
  ans = 0;
  for(d = min(n, 1000000ll);d >= 1;-- d) {
    for(a = 1;a <= n / d;++ a) {
      if(1e12 / R / R / d / d - a * 1.00 * a * 1.00 <= eps) break;
      if(a > 1e6) break;
      ans += mu[d] * min(n / d, (int)sqrt(1e12 / R / R / d / d - a * 1.00 * a * 1.00 - eps));
    }
  }
  printf("Case #%lld: %lld\n", ++ CCC, ans + 2);
  return ;
}
signed main() {
  memset(is, true, sizeof is);
	mu[1] = 1;
  for(int i = 2;i < NT;++ i) {
    if(is[i]) {
      pri[Cnt ++] = i;
      mu[i] = -1;
    }
    for(int j = 0;j < Cnt && i * pri[j] < NT;++ j) {
      is[i * pri[j]] = false;
			mu[i * pri[j]] = -mu[i];
      if(i % pri[j] == 0) {
				mu[i * pri[j]] = 0;
				break;
      } else  mu[i * pri[j]] = -mu[i];
    }
  }
  cin >> T;
  while(T --) solve();
  return 0;
}
```
