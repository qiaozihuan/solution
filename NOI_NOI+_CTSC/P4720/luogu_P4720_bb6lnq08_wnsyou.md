# exLucas 扩展卢卡斯算法

[OI-wiki Link](https://oi-wiki.org/math/number-theory/lucas/#exlucas-%E7%AE%97%E6%B3%95)

上文的卢卡斯定理，主要受限于 $P$ 范围要小**且是质数**，若 $P$ 为较小的合数，则需要扩展卢卡斯算法来解决。

首先考虑对 $P$ 质因数分解，令 $P=p_1^{k_1} \times p_2^{k_2}\times \cdots \times p_t^{k_t}$。

再考虑下面这个式子（$1\leqslant i \leqslant t$）：

$$C_n^m\equiv\frac{n!}{m!\times (n-m)!} \pmod {p_i^{k_i}}$$

（有点懒，下文 $p=p_i,k=k_i$）

由于可能存在 $m!$ 为 $p^k$ 的倍数导致原式子无意义，考虑把 $p$（不是 $p^k$）全部提取出来。

$$C_n^m\equiv \frac{a\times p^x}{b\times p^y\times c\times p^z}\equiv \frac{a}{b\times c} \times p^{x-y-z}\pmod {p^k}$$

注意到若 $x-y-z\geqslant k$ 则原式 $\equiv 0\pmod{p^k}$，否则考虑如何求解 $\frac{a}{b\times c}\pmod{p^k}$。

对于 $a$，它是 $n! \div p^x$，观察一下：

![](https://cdn.luogu.com.cn/upload/image_hosting/zj7q3a6s.png?x-oss-process=image/resize,m_lfit,h_340,w_450)

对于上图中例子，$a$ 可以变成红框外数乘积乘上 $6!$，$6!$ 可以递归处理，考虑红框外数如何计算。

![](https://cdn.luogu.com.cn/upload/image_hosting/bu728293.png?x-oss-process=image/resize,m_lfit,h_340,w_450)

再次发现，两个绿框在模 $p$ 意义下相等，推广一下，$n!$ 在模 $p^k$ 意义下就会有 $\lfloor \frac{n}{p^k}\rfloor$ 组，假定一组中数字乘积为 $m$，则这些绿框中的数乘积为 $m^{\lfloor \frac{n}{p^k}\rfloor}$，由于绿框大小为 $p^{k-1}\times (p-1)$，可以直接暴力求 $m$，再快速幂求解 $m^{\lfloor \frac{n}{p^k}\rfloor}$。

再看蓝框，由于其无法组成绿框，则它的大小必然小于绿框，同样暴力即可。这样，我们就求完了 $a\pmod{p^k}$。

$b,c$ 也是同理，但求完以后还要求出逆元。因为 $p^k$ 不一定为质数，所以不能用费马小定理，要用扩欧求逆元。

至此，我们已经求出了一组 $C_n^m\pmod{p_i^{k_i}}$，最后的问题在于，如何把每一个 $i$ 的答案统在一起。

这个也不难，使用中国剩余定理即可解决。

~~所以扩展卢卡斯算法跟卢卡斯定理有什么联系吗？~~

### Code

```cpp
#include <iostream>
#define _1 (__int128)1

using namespace std;
using ll = long long;

void FileIO (const string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

ll n, m;
int P, P_, p[10], k[10], t, a[10], b[10], ans;

int qmod (int x, ll y, int md) {
  int ret = 1;
  while (y) ret = (y & 1 ? 1ll * ret * x % md : ret), x = 1ll * x * x % md, y >>= 1;
  return ret;
}

int GetAns (ll x, int p, int k, int rp) {
  if (!x) return 1;
  int ret = GetAns(x / p, p, k, rp), m = 1;
  for (int i = 1; i <= rp; i++)
    if (i % p != 0) 
      m = 1ll * m * i % rp;
  ret = 1ll * ret * qmod(m, x / rp, rp) % rp;
  for (ll i = x / rp * rp + 1; i <= x; i++)
    if (i % p != 0)
      ret = 1ll * ret * (i % rp) % rp;
  return ret;
}

ll F (ll n, int p) {
  if (n < p) return 0;
  return (n / p) + F(n / p, p);
}

ll exgcd (ll a, ll b, ll &x, ll &y) {
  if (!b) {
    x = 1, y = 0;
    return a;
  }
  int d = exgcd(b, a % b, x, y);
  swap(x, y), y -= x * (a / b);
  return d;
}

signed main () {
  ios::sync_with_stdio(0), cin.tie(0);
  // FileIO("");
  cin >> n >> m >> P, P_ = P;
  for (int i = 2; i * i <= P; i++) if (P % i == 0) {
    p[++t] = i;
    while (P % i == 0) P /= i, k[t]++;
  }
  if (P > 1) p[++t] = P, k[t] = 1;
  for (int i = 1; i <= t; i++) {
    int rp = 1;
    ll x, y, y_;
    for (int j = 1; j <= k[i]; j++) rp *= p[i];
    exgcd(rp, GetAns(m, p[i], k[i], rp), x, y), exgcd(rp, GetAns(n - m, p[i], k[i], rp), x, y_), y = (y % rp + rp) % rp, y_ = (y_ % rp + rp) % rp;
    int c = 1ll * y * y_ % rp * GetAns(n, p[i], k[i], rp) % rp;
    ll d = F(n, p[i]) - F(m, p[i]) - F(n - m, p[i]);
    if (d >= k[i]) b[i] = 0;
    else {
      for (int j = 1; j <= d; j++) c = 1ll * c * p[i] % rp;
      b[i] = c;
    }
    a[i] = rp;
  }
  for (int i = 1; i <= t; i++) {
  	ll x, y;
  	exgcd(a[i], P_ / a[i], x, y), y = (y % a[i] + a[i]) % a[i];
    ans = (ans + 1ll * b[i] * y % P_ * (P_ / a[i])) % P_;
  }
  cout << ans;
  return 0;
}
```
