计数题先考虑刻画结构。

如果没有 $c_i$，那 $t$ 显然是 $1,2,3,\dots,n$。然后考虑 $c_i$ 的影响，加入一个 $c_{p_i}$ 后，若 $c_{p_i}=i$ 则会导致 $t_i \gets t_i+1$，随后会发生一些连锁反应：若 $c_{p_{i+1}}=i$，则 $t_{i+1}$ 也往后推一位，以此类推。直到某个 $c_{p_j} \neq i$，然后 $t_{j} \gets i$，终止，直观来讲就是会导致 $t_i,t_{i+1},\dots,t_j$ 循环往右移一位。

于是你会有若干个不相交的段，段之间不影响，段的开头是引起反应的 $i$，结尾是终止的 $j$。满足 $\forall k \in [i,j),c_{p_k}=i$ 且 $c_{p_j} \neq i$。注意 $c_{p_j}$ 可能 $=p_j$ 但是我们不认为它是一个新段的开头，因为它是为了终止 $i$ 的。

有个 $\neq$ 的限制，把它容斥掉即可。于是有一个 DP：$f_{i,j}$ 表示考虑完前 $i$ 个位置，钦定无限制的 $\neq$ 有 $j$ 个时的总和。转移考虑下一个段的结尾 $k$，则 $[i+1,k]$ 是一个新的段（$k=i+1$ 时就代表了 $c_{p_{i+1}} \neq i+1$ 时，即 $c_{p_{i+1}}$ 不产生影响）。

考虑若 $k$ 钦定无限制，设 $m=\sum\limits_{x=1}^{n} [c_x=i+1]$，可得 $f_{k,j+1} \gets f_{k,j+1}+A_{m}^{k-i-1} \times f_{i,j} \times g_{i+1,k}$。这里 $g_{l,r}$ 代表当 $\forall i \in [l,r),t_i=i+1$ 且 $t_r=l$ 时 $\prod\limits_{i=l}^{r} (a_it_i+b_i)$ 的值，这个不难预处理出来。$A_{n}^{m}$ 是排列数。

若钦定 $k$ 违背也是差不多的，记得有个 $-1$ 的容斥系数。

不难发现枚举 $k$ 的总量其实只要 $O(\sum m)=O(n)$，所以总时间复杂度是 $O(n^2)$。

对了最终计算答案时末尾的段可能没法有 $j$ 终止，即段不完整。需要枚举最后一个段的开头 $i+1$ 特殊处理。令 $h_i=\prod\limits_{j=i}^{n} (a_j(j+1)+b_j)$，$h_{n+1}=1$，$m$ 同样定义。则答案是 $\sum\limits_{i=0}^{n} h_{i+1} \times A_{m}^{n-i} \times (\sum\limits_{j=0}^{i} f_{i,j} \times j!)$。

:::info[code]
```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;
using pil = pair<int, ll>;
using ull = unsigned long long;

const int MAXN = 5e3 + 5, MOD = 998244353;

int n, cnt[MAXN], a[MAXN], b[MAXN], f[MAXN][MAXN], val[MAXN][MAXN], fac[MAXN], inv[MAXN];

int A(int n, int m){ return n < m ? 0 : 1ll * fac[n] * inv[n - m] % MOD; }

int main(){ 
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for(int i = 1, x; i <= n; i++){
    cin >> x;
    cnt[min(x, n + 1)]++;
  }
  for(int i = 1; i <= n; i++) cin >> a[i];
  for(int i = 1; i <= n; i++) cin >> b[i];
  for(int i = 1; i <= n; i++){
    val[i][i] = (1ll * a[i] * i + b[i]) % MOD;
    int tmp = 1;
    for(int j = i + 1; j <= n; j++){
      tmp = 1ll * tmp * (1ll * a[j - 1] * j % MOD + b[j - 1]) % MOD;
      val[i][j] = 1ll * tmp * (1ll * a[j] * i % MOD + b[j]) % MOD;
    }
  }
  inv[0] = inv[1] = fac[0] = fac[1] = 1;
  for(int i = 2; i <= n; i++){
    fac[i] = 1ll * fac[i - 1] * i % MOD;
    inv[i] = 1ll * (MOD - MOD / i) * inv[MOD % i] % MOD;
  }
  for(int i = 2; i <= n; i++) inv[i] = 1ll * inv[i - 1] * inv[i] % MOD;
  f[0][0] = 1;
  for(int i = 0; i < n; i++){
    for(int j = 0; j <= i; j++){
      for(int k = i + 1; k <= min(n, i + cnt[i + 1] + 1); k++){
        int v = 1ll * A(cnt[i + 1], k - i - 1) * f[i][j] % MOD * val[i + 1][k] % MOD;
        (f[k][j + 1] += v) %= MOD;
      }
      for(int k = i + 1; k <= min(n, i + cnt[i + 1]); k++){
        int v = 1ll * A(cnt[i + 1], k - i) * f[i][j] % MOD * val[i + 1][k] % MOD;
        (f[k][j] += MOD - v) %= MOD;
      }
    }
  }
  int ans = 0;
  for(int i = 0; i <= n; i++){
    int tmp = A(cnt[i + 1], n - i);
    for(int j = i + 1; j <= n; j++) tmp = 1ll * tmp * (1ll * a[j] * (j + 1) % MOD + b[j]) % MOD;
    for(int j = 0; j <= i; j++){
      (ans += 1ll * tmp * f[i][j] % MOD * fac[j] % MOD) %= MOD;
    }
  }
  cout << ans;
  return 0;
}
``````
:::
