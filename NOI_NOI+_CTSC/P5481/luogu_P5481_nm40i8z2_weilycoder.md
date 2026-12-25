提供另一种处理组合数的方法。

简单转换一下题意，假设已经计算出每行的方案数 $s$，显然只需计算 $s$ 取 $n$ 的排列数 $A_{s}^{n}$，由排列数的定义式，显然这里 $s$ 可以取模。

再注意到由于每行是按单调不降排序的，只需要考虑每个数出现了几次，使用隔板法得到

$$
s = C_{m+k-1}^{m}=\dfrac{(m+k-1)(m+k-2)\cdots k}{m!}
$$

由于本文重点是提供另一种计算以上式子的方法，因此推导部分写得比较简略，你可以参考其他题解。

其他题解都选择对 $s$ 的分母进行质因数分解，再使用类似筛法的过程从序列 $k,k+1,\cdots,k+m-1$ 中除掉这些质因数。

~~筛法太高级了，我想不到~~

但是，我们发现这些质因数并不都需要用到，实际上，我们可以只处理 $p$ 的质因子。

例如，假设 $p=p_1^{c_1}p_2^{c_2}\dots$，我们可以将 $s=\dfrac{a}{b}$ 写成类似这样的形式：

$$
s=\dfrac{a'p_1^{x_1}p_2^{x_2}\dots}{b'p_1^{y_1}p_2^{y_2}\dots}
$$

显然 $b'$ 与 $p$ 互质，因为不互质的部分已经被提出来了。这样 $\dfrac{a'}{b'}$ 部分可以直接求 $b'$ 的逆元计算；后半部分有 $\dfrac{p_1^{x_1}p_2^{x_2}\dots}{p_1^{y_1}p_2^{y_2}\dots}=p_1^{x_1-y_1}p_2^{x_2-y_2}\dots$。 

参考代码：

~~提出 $p$ 的质因子的部分也可以用类似筛法的形式做，但我不是没想到筛法吗~~

```cpp
#include <bits/stdc++.h>
using namespace std;

void exgcd(int64_t a, int64_t b, int64_t &x, int64_t &y) {
  if (!b)
    return x = 1, y = 0, void();
  exgcd(b, a % b, y, x);
  y -= a / b * x;
}

int64_t inv(int64_t a, int64_t p) {
  int64_t x, y;
  exgcd(a, p, x, y);
  return (x % p + p) % p;
}

size_t fast_pow(size_t a, size_t b, size_t p) {
  size_t res = 1;
  for (; b; b >>= 1, a = a * a % p)
    if (b & 1)
      res = res * a % p;
  return res;
}

vector<size_t> get_p(size_t p) {
  vector<size_t> res;
  for (size_t i = 2; i * i <= p; ++i) {
    if (p % i == 0)
      res.push_back(i);
    while (p % i == 0)
      p /= i;
  }
  if (p > 1)
    res.push_back(p);
  res.shrink_to_fit();
  return res;
}

size_t comb(size_t n, size_t m, size_t p) {
  auto primes = get_p(p);
  size_t res = 1, b = 1;
  vector<size_t> exp(primes.size());
  for (size_t i = 0; i < m; ++i) {
    size_t x = n - i;
    for (size_t j = 0; j < primes.size(); ++j) {
      while (x % primes[j] == 0) {
        x /= primes[j];
        ++exp[j];
      }
    }
    res = res * x % p;
  }
  for (size_t i = 1; i <= m; ++i) {
    size_t x = i;
    for (size_t j = 0; j < primes.size(); ++j) {
      while (x % primes[j] == 0) {
        x /= primes[j];
        --exp[j];
      }
    }
    b = b * x % p;
  }
  res = res * inv((int64_t)b, p) % p;
  for (size_t i = 0; i < primes.size(); ++i)
    if (exp[i])
      res = res * fast_pow(primes[i], exp[i], p) % p;
  return res;
}

size_t perm(size_t n, size_t m, size_t p) {
  size_t res = 1;
  for (size_t i = 0; i < m; ++i)
    res = res * (p + n - i) % p;
  return res;
}

int main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  size_t n, m, k, p;
  cin >> n >> m >> k >> p;
  size_t s = comb(k + m - 1, m, p);
  cout << perm(s, n, p) << '\n';
  return 0;
}
```
