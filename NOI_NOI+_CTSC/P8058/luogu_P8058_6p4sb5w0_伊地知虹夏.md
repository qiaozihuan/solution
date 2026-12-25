tag：整除分块，线性筛，类欧几里德算法，stern-brocot tree。

首先考虑如何求 $\dfrac{p}{q}$ 的排名
${\rm Rnk}(p,q) = \sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n}[(i,j)=1][jq \le ip]$，莫比乌斯反演一下得到 ${\rm Rnk}(p, q) = \sum\limits_{d=1}^{n}\mu(d)\sum\limits_{i=1}^{[\frac{n}{d}]} [\frac{pi}{q}]$。后面这个东西可以类欧几里德算法做，套个线性筛和整除分块可以 $\mathcal O(n)$ - $\mathcal O({\sqrt n}\log n)$ 求出。

我们考虑二分出一个 $\frac{p}{q}$ 满足 ${\rm Rnk}(p,q) = k$，但我们不想写复杂的 stern-brocot tree 上二分，也怕实数二分精度不够，该怎么办呢？

考虑倍增，每次 $(p,q)\to (2p,2q)$，若 $(p + 1, q)$ 仍然满足 ${\rm Rnk} \le k$，则 $p \to p + 1$。我们倍增 $\log$ 次即可找到一组满足 ${\rm Rnk}(p,q) = k$ 的 $(p,q)$。（这里我不会证明，有老哥证出来了可以发我学习一下）。

现在就可以在 stern-brocot tree 上二分找到 $(p,q)$ 在 $n$ 阶 Farey 序列上的前驱了，时间复杂度 $\mathcal O(n + {\sqrt n} \log^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef __int128_t i128;
#define rep(i,l,r) for (int i = l; i <= r; i ++)
#define rrp(i,l,r) for (int i = r; i >= l; i ++)
const int N = 1e7 + 5;
int n, mu[N]; LL k;
bool vis[N];
LL F (LL a, LL b, LL c, LL n)
{
	if (!a) return (b / c) * (n + 1);
	if (a >= c || b >= c) 
    return F(a % c, b % c, c, n) + (n + 1) * (b / c) 
    + 1LL * (a / c) * n * (n + 1) / 2;
	LL f = ((i128)a * n + b) / c;
  if (f == 0) return 0;
	return n * f - F(c, c - b - 1, a, f - 1);
}
LL calc(LL p, LL q) {
  LL res = 0;
  for (int l = 1, r; l <= n; l = r + 1)
    res += (mu[r = n / (n / l)] - mu[l-1]) * F(p, 0, q, n / l);
  return res;
}
void fakemain() {
  cin >> n >> k, mu[1] = 1;
  static int _m = 0, p[N / 10];
  rep (i, 2, n) {
    if (!vis[i]) p[++ _m] = i, mu[i] = -1;
    for (int j = 1; j <= _m; j ++) {
      if (i > n / p[j]) break;
      vis[i * p[j]] = 1;
      if (i % p[j] == 0) break;
      mu[i * p[j]] = -mu[i];
    }
  }
  rep (i, 1, n) mu[i] += mu[i-1];
  LL x = 0, y = 1;
  rep (i, 1, 60) {
    x <<= 1, y <<= 1;
    if (calc(x + 1, y) <= k) ++ x;
  }
  int a = 0, b = 1, c = 1, d = 1;
  while (1) {
    int e = a + c, f = b + d;
    if (f > n) break;
    if ((i128)e * y < (i128)f * x) a = e, b = f;
    else c = e, d = f;
  }
  cout << a << ' ' << b;
}
signed main() {
  int T = 1;
  // cin >> T;
  while (T --) fakemain();
  cerr << 1. * clock() / 1000000 << "s\n";
  return 0;
}
```
