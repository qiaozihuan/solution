好题。

式子一定要认真推，不然就完蛋咯。

首先显然我们需要求出贪心策略。直接对于一种莫名其妙的方案是不好算的，而且一般这种题由于贪心的决策可以让局面变得不那么复杂，于是我们考虑从第一次开始计算。

不妨考虑第一次匹配失败的情况，第二次匹配的选手需要利用第一次匹配失败的信息找到最优解。

首先我们来感性地思考一下，如果选择的是跟前两个无关的锁和钥匙是不优的，因为这样我们几乎什么都没能利用到。然后我们来考虑是用第一把钥匙去匹配另一个锁还是第一个锁去匹配另一个钥匙。

我们来计算一下概率，首先锁去找钥匙匹配成功的概率很好算，令锁个数为 $m$，没用的钥匙个数为 $k$，那么概率就是 $\frac 1 {n + m-1}$，并且不难发现匹配了 $i$ 把钥匙后匹配成功的概率为 $\frac 1 {n+m-i}$。

然后再计算钥匙去匹配锁的概率。但是让人有点心虚的是这个钥匙可能是没用的。不过由于锁的个数更少，所以可能让钥匙去匹配锁也能有较大概率撞对。总之老老实实算概率，这里有个显然错的方法，就是我们可能觉得需要先保证它是有用的，于是就先乘个 $\frac m {m+k}$，这显然是有问题的，因为既然第一把钥匙已经失配了一次，那么理论上它是无用钥匙的概率就会更大。

总之我们换一种角度考虑概率，由于我们已知它不匹配第一个锁，而第一个锁有另一个钥匙匹配，而我们现在的第一个钥匙一定不是匹配第一个锁的钥匙，所以相当于这个钥匙是在 $m+k-1$ 个钥匙里随机选择，那么概率为 $\frac 1 {m+k-1}$。

到这里我们发现两种匹配方式的概率一样！这个貌似有点麻烦，我们考虑既然已经选择了一条路，那么我们就不会切换别的方案了，感性上是因为我们针对的物品获得的都是专属于它的信息，去拿别的物品做匹配一定不优。实际上算算概率也是如此，首先如果第一个钥匙匹配了 $i$ 个锁都失败了，那么它的下一次概率也是 $\frac 1 {n+m-i}$，就是沿着刚刚的思路，我们已知这个钥匙只会在 $n+m-i$ 个钥匙随机取了。然而这个时候如果让锁去匹配钥匙得到的信息则会少很多。

别忘了我们似乎还没算第三种选法的概率，也就是选开始两个物品之外的物品匹配，虽然感性上很劣，~~但是事实上也很劣~~，我们还是尝试算一下概率，其实就是对于一个锁算选出钥匙的概率，就算我们已经知道第一个钥匙匹配的不是它，那当前的概率也是 $\frac {1} {m+k-1}$，而且我们还不知道，所以肯定更劣。

那么我们可以很自然的设 $f(j,k,i)$ 表示 $j$ 个锁还没匹配并且还剩 $k$ 个无用的钥匙，当前轮到第 $i$ 个人操作的概率。转移考虑钥匙找锁的概率为 $\frac {j-1}{2j+k-2}$，因为能找的锁有 $j-1$ 个，能找的钥匙却有 $j+k-1$ 个，然后如果这个钥匙是没用的，那么有

$$\frac{j-1}{2j+k-2}\times \frac{k}{m+k}\times f(j,k,i)\rightarrow f(j,k-1,i+m)$$

然后如果钥匙是有用的，有

$$\frac{j-1}{2j+k-2}\times \frac{1}{m+k}\times f(j,k,i)\rightarrow f(j-1,k,i+l)$$

其中 $1\le l\le j$。然后如果是锁找钥匙，有

$$\frac{j+k-1}{2j+k-2}\times\frac{1}{m+k}\times f(j,k,i)\rightarrow f(j-1,k,i+l)$$

其中 $1\le l\le j+k$。

然后考虑优化，我们发现转移只有 $l$ 在变，前缀和搞一搞就好了。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i (l); i <= (r); ++ i)
#define rrp(i, l, r) for (int i (r); i >= (l); -- i)
#define eb emplace_back
using namespace std;
#define pii pair <int, int>
#define inf 1000000000
#define ls (p << 1)
#define rs (ls | 1)
constexpr int N = 100 + 5, M = 5e3 + 5, B = 305, P = 1e9 + 7;
typedef long long ll;
typedef unsigned long long ull;
inline int rd () {
  int x = 0, f = 1;
  char ch = getchar ();
  while (! isdigit (ch)) {
    if (ch == '-') f = -1;
    ch = getchar ();
  }
  while (isdigit (ch)) {
    x = (x << 1) + (x << 3) + (ch ^ 48);
    ch = getchar ();
  }
  return x * f;
}
int qpow (int x, int y, int p = P) {
  int ret (1);
  for (; y; y >>= 1, x = x * x % p) if (y & 1) ret = ret * x % p;
  return ret;
}
int n, m, K;
int f[M][55][55], inv[M << 3], ans[N], i2;
int pf[M][55][55];
void add (int j, int k, int i, int d, int p) {
  int w (d / n); d %= n;
  (f[j][k][i] += w * pf[j + 1][k][n - 1] % P * p) %= P;
  (ans[(i + n - 1) % n] += w * pf[j + 1][k][n - 1] % P * p) %= P;
  if (i - d <= 0) {
    (f[j][k][i] += pf[j + 1][k][i - 1] * p) %= P;
    (ans[(i + n - 1) % n] += pf[j + 1][k][i - 1] * p) %= P;
    int ps (i - d + n);
    (f[j][k][i] += (pf[j + 1][k][n - 1] + P - pf[j + 1][k][ps - 1]) * p) %= P;
    (ans[(i + n - 1) % n] += (pf[j + 1][k][n - 1] + P - pf[j + 1][k][ps - 1]) * p) %= P;
  } else
    (f[j][k][i] += (pf[j + 1][k][i - 1] - pf[j + 1][k][i - d - 1] + P) * p) %= P,
    (ans[(i + n - 1) % n] += (pf[j + 1][k][i - 1] - pf[j + 1][k][i - d - 1] + P) * p) %= P;
}
void solve () {
  i2 = (P >> 1) + 1;
  n = rd (), m = rd (); K = rd ();
  memset (ans, 0, sizeof ans);
  rep (i, 1, (m + K) << 2) inv[i] = qpow (i, P - 2);
  rep (i, 0, m + 1) memset (f[i], 0, sizeof f[i]), memset (pf[i], 0, sizeof pf[i]);
  f[m][K][0] = 1;
  rrp (j, 0, m) {
    rrp (k, 0, K) {
      rep (i, 0, n - 1) {
        int p ((j - 1) * inv[j - 1 + j + k - 1] % P);
        int pp (j * inv[j * 2 + k] % P);
        add (j, k, i, j + 1, pp * inv[j + k + 1] % P);
        add (j, k, i, j + k + 1, (1 - pp + P) * inv[j + k + 1] % P);
        if (k) (f[j][k - 1][(i + j) % n] += f[j][k][i] * k % P * inv[j + k] % P * p) %= P;
        pf[j][k][i] = ((i ? pf[j][k][i - 1] : 0) + f[j][k][i]) % P;
      }
    }
  }
  int sum (0);
  rep (i, 0, n - 1) printf ("%lld ", ans[i]), sum += ans[i]; puts ("");
}
int32_t main () {
  // freopen ("1.in", "r", stdin);
  // freopen ("1.out", "w", stdout);
  for (int T (1); T; -- T) solve ();
}
```
