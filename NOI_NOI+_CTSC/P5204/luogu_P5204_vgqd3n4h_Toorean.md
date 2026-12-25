小清新计数题。

#### [P5204 [USACO19JAN] Train Tracking 2 P](https://www.luogu.com.cn/problem/P5204)

> 有一个长度为 $n$ 的序列 $a_i\in[1,10^9]$，可以重复。给出 $k$，以及对于所有 $i\in[1,n-k+1]$ 的 $c_i=\min\limits_{i=l}^{i+k-1}a_i$，求 $a_i$ 的可能数量。

考虑相邻 $c_i$ 的意义：

-  $c_i>c_{i-1}$，右移一个单位失去的是 $a_{i-1}$，故 $a_{i-1}=c_{i-1}$。
- $c_i<c_{i-1}$，右移得到的是 $a_{i+k-1}$，故 $a_{i+k-1}=c_i$。
- $c_i=c_{i-1}$，看来没啥贡献？

实际上是有意义的，如上我们可以确定某些位置的值。如果对于这些未知位置直接算，显然会有不合法的情况。考虑这些确定值，会将整个 $a_i$ 划分成多个区间。

考虑 $c_i$ 的实际意义，发现没有确定位置的 $c_i$ 会确定一些位置的最小值。考虑滑动窗口，把每个位置可能的最小值求出。于是将 $a_i$ 划分成多段**极长**的连续段，显然段之间相互独立，设 $f(len,v)$ 表示长度为 $len$，最小值为 $v$ 的合法分配方案。按位 dp 即可，这个方程也很简单，只需保证任意连续长度为 $k$ 段存在一个 $v$ 即可。

::::info[Code]
```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using ll = long long;
using namespace std;

const int P = 1e9 + 7;
const int N = 1e5 + 10;

bool vis[N];
int lim[N];
int q[N << 1], hd = 1, tl = 0;

ll qpow (ll base, ll k) {
    ll res = 1;
    base %= P;
    while (k) {
        if (k & 1) res = res * base % P;
        base = base * base % P;
        k >>= 1;
    }
    return res;
}

int n, k;
int c[N];

ll calc (int len, int v) {
    if (len <= 0) return 1;
    ll ways = 1000000000 - v + 1;
    if (ways <= 0) return 0; 
    
    ll coef = qpow (ways - 1, k);
    vector <ll> dp (len + 1);
    dp[0] = 1;
    
    for (int i = 1; i <= len; i ++) {
        ll val = (dp[i - 1] * ways) % P;
        if (i == k) val = (val - coef + P) % P;
        else if (i > k) val = (val - dp[i - k - 1] * coef % P + P) % P;
        dp[i] = val;
    }
    return dp[len];
}

int main (void) {

    scanf ("%d%d", &n, &k);
    for (int i = 1; i <= n - k + 1; i ++) scanf ("%d", c + i);
    for (int i = 1; i <= n - k; i ++) {
        if (c[i] < c[i + 1]) vis[i] = true;      
        if (c[i] > c[i + 1]) vis[i + k] = true;  
    }

    int j = 1;
    for (int i = 1; i <= n; i ++) {
        int R = min (n - k + 1, i);
        while (j <= R) {
            while (tl >= hd && c[ q[tl] ] <= c[j]) q[tl --] = 0;
            q[++ tl] = j ++;
        }
        int l = max (1, i - k + 1);
        while (tl >= hd && q[hd] < l) q[hd ++] = 0;
        lim[i] = c[ q[hd] ];
    }

    ll ans = 1;
    for (int i = 1; i <= n; ) {
        if (vis[i]) {
            i ++; 
            continue;
        }
        int j = i;
        while (j + 1 <= n && !vis[j + 1]) j ++;
        ans = ans * calc (j - i + 1, lim[i]) % P;
        i = j + 1;
    }

    printf ("%lld\n", ans);

    return 0;
}
```
::::
