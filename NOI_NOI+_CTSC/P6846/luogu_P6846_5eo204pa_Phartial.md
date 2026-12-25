首先注意到，对于一种改变 $x$ 条边的 DAG 定向方案，将其中所有边反向，就能一一对应到另一种改变 $m-x$ 条边的 DAG 定向方案。于是我们只需要计数有多少种定向方案能得到一个 DAG，并将其乘上 $\frac{m}{2}$ 即可。

设 $f(S)$ 为有多少种定向方案使得点导出子图 $S$ 为一个 DAG。转移考虑枚举所有入度为 $0$ 的点，但是入度为 $0$ 的点集恰好为 $T$ 不好算，尝试容斥。设 $g(S,T)$ 为有多少种定向方案使得点导出子图 $S$ 为一张入度为 $0$ 的点**恰好**是 $T$ 的 DAG。那么有 $\displaystyle f(S)=\sum_{T\subseteq S,T\ne\varnothing} g(S,T)$。同时设 $h(S,T)$ 为有多少种定向方案使得点导出子图 $S$ 为一张入度为 $0$ 的点**至少**是 $T$ 的 DAG，有 $h(S,T)=w(T)f(S\setminus T)$（其中 $w(T)=[T\text{ 是独立集}]$），同时有 $\displaystyle h(S,T)=\sum_{G\supseteq T} g(S,G)$，对其做子集反演可知 $\displaystyle g(S,T)=\sum_{G\supseteq T} h(S,G)(-1)^{|G|-|T|}$。

于是有：

$$
\begin{aligned}
  f(S)
  &=\sum_{T\subseteq S,T\ne\varnothing} g(S,T)\\
  &=\sum_{T\subseteq S,T\ne\varnothing}\sum_{G\supseteq T} h(S,G)(-1)^{|G|-|T|}\\
  &=\sum_{G\subseteq S,G\ne\varnothing} h(S,G)\sum_{T\subseteq G,T\ne\varnothing}(-1)^{|G|-|T|}\\
  &=\sum_{G\subseteq S,G\ne\varnothing} h(S,G)(0-(-1)^{|G|})\\
  &=-\sum_{G\subseteq S,G\ne\varnothing} w(G)f(S\setminus G)(-1)^{|G|}\\
\end{aligned}
$$

直接做就是 $\Theta(3^n)$ 的，能不能再给力一点啊？

设 $t(S)=-w(S)(-1)^{|S|}$，那么有 $f=f\times t+1$，这里的 $\times$ 是子集卷积，于是有 $f=\frac{1}{1-t}$，用集合幂级数求逆即可做到 $\Theta(2^n n^2)$。

下面的代码是 $\Theta(3^n)$ 的。

```cpp
#include <iostream>

using namespace std;

const int kN = 18, kM = 998244353;

int n, m, f[1 << kN];
bool e[kN][kN], w[1 << kN];

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for (int i = 1, x, y; i <= m; ++i) {
    cin >> x >> y, --x, --y;
    e[x][y] = e[y][x] = 1;
  }
  for (int i = 0; i < (1 << n); ++i) {
    w[i] = 1;
    for (int j = 0; j < n; ++j) {
      for (int k = 0; k < n; ++k) {
        w[i] &= !(i >> j & 1) || !(i >> k & 1) || !e[j][k];
      }
    }
  }
  f[0] = 1;
  for (int i = 1; i < (1 << n); ++i) {
    for (int j = i; j; j = j - 1 & i) {
      f[i] = (f[i] + w[j] * f[i ^ j] * (__builtin_parity(j) ? 1 : -1)) % kM;
    }
  }
  cout << 1LL * (f[(1 << n) - 1] + kM) * m % kM * ((kM + 1) / 2) % kM;
  return 0;
}
```
