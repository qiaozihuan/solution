upd：容斥式子写错了，修一下。

---

首先注意到 $f(i)$ 是一个等比数列求和，直接化简：

$$xf(i)-f(i)=x^{i+1}-1\Rightarrow f(i)=\frac{x^{i+1}-1}{x-1}$$

下面的 $x-1$ 为定值，扔掉，于是所求目标即为：

$$\operatorname{lcm}^{n}_{i=1} (x^{a_i+1}-1)$$

直接维护 $\operatorname{lcm}$ 的话数字显然太大了，无法计算。我们注意到 $\operatorname{lcm}$ 是对于每个质因数的指数求 $\max$，而 $\gcd$ 是对每个质因数的指数求 $\min$，于是不妨令 $S$ 表示所有数组成的集合，直接 min-max 容斥，可以得到：

$$\operatorname{lcm}^{n}_{i=1}(x^{a_i+1}-1)=\prod_{\varnothing \neq T\subseteq S}\left(\gcd_{v\in T}(x^{v+1}-1)\right)^{(-1)^{|T|+1}}$$

现在目标来到如何快速求 $\gcd(x^{a}-1,x^{b}-1)$。首先给出结论：这玩意是 $x^{\gcd(a,b)}-1$。证明如下：

首先考虑辗转相除的过程，我们只需要证明辗转相除每一步都是正确的，也就是 $\gcd(x^{a}-1,x^{a+b}-1)=x^{a}-1$。直接发挥注意力拆开右边：

$$\begin{aligned}&\gcd(x^a-1,x^{a+b}-1)\\=&\gcd(x^a-1,(x^a-1)(x^b+1))\\=&\gcd(x^a-1,(x^a-1)x^b+(x^b-1))\\=&\gcd(x^a-1,x^b-1)\end{aligned}$$

于是得证，维护的时候就不需要维护完整 $\gcd$，维护指数即可。直接枚举子集进行 min-max 容斥是 $O(2^{N}\times N\log V)$ 的，显然会炸掉。注意到 $\gcd$ 会有很多重复，于是我们可以把指数去重，然后把同一个 $\gcd$ 造成的贡献存在一个 map 里面，每一次拿出来就可以了。具体的， map 里面，对于 $v$ 维护的是：

$$w(v)=\sum_{\varnothing\neq T\subseteq S}\left[\gcd_{k\in T}(x^{k+1}-1)=x^v-1\right]\times(-1)^{|T|+1}$$

每一次贡献取反，所以插入一个数 $k$ 的时候，枚举先前的所有 $w$，对于 $w(\gcd(k,v))$ 扣除掉 $w(v)$ 即可。可以计算答案为：

$$\dfrac{\displaystyle\prod (x^v-1)^{w(v)}}{x-1}$$

分析一下复杂度，$\gcd$ 值数量有一个上界就是每个数的约数个数之和，每一次遍历一个数选择是否插入是 $O(n)$ 的，再加上 $\gcd$ 和 map 的 $\log$，总复杂度 $O(n^2d(V)\log V)$，由于跑不满可以通过。注意处理一下快速幂中负指数幂的情况。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for(int i = (l); i <= (r); i ++ )
#define per(i, l, r) for(int i = (l); i >= (r); i -- )
#define int long long
#define endl '\n'
using namespace std;

const int N = 100 + 5;
const int MOD = 1e9 + 7;
int x, n, a[N], ans = 1;
map<int, __int128> mp, tmp;
void add(int &x, int y) { x += y; if(x >= MOD) x -= MOD; }

int qpow(int x, __int128 b = MOD - 2) {
  if(b < 0) return qpow(qpow(x, -b));
  int res = 1;
  for(; b; b >>= 1, x = x * x % MOD)
    if(b & 1) res = res * x % MOD;
  return res;
}

signed main() {
  ios :: sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> x >> n;
  x %= MOD;
  rep(i, 1, n) {
    cin >> a[i];
    a[i] ++ ;
    tmp = mp;
    for(auto [v, w] : tmp) mp[__gcd(v, a[i])] -= w;
    mp[a[i]] ++ ;
  }
  for(auto [v, w] : mp) ans = ans * qpow(qpow(x, v) - 1, w) % MOD;
  cout << ans * qpow(x - 1) % MOD << endl;
  return 0;
}
```
