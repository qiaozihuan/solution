## 性质

注意到一个要求：初始 $a_i$ 构成的多重集和懒惰排序之后的值构成的多重集要求完全相同。

考虑最大值 $a_{\max}$。

显然 $a_{\max}$ 后面不能跟 $a_{\max}-2$、$a_{\max}-3$ 之类的数。否则在一次传递之后，这个 $a_{\max}$ 就损失掉了，最后的 $a_{\max}$ 的数量一定要少一个。

所以 $a_{\max}$ 后面只能跟 $a_{\max}-1$ 或者 $a_{\max}$。

考虑最后一个 $a_{\max}=3$，它的后面跟了一些 $a_{\max}-1=2$，然后又跟了 $a_{\max}-2=1$。模拟一下发现我们得到 $2,2,2,2,2,2$，$a_{\max}$ 损失掉了。

类似地，我们可以得到结论：$a_{\max}$ 后面不能跟小于 $a_{\max}-1$ 的数。即使不相邻也不行。

这个结论可以扩展到对于任意 $i<j$，都要满足 $a_j\ge a_i-1$，这样的序列也一定可以懒惰排序。

## 模型

考虑刻画满足以上性质的序列。

按单调增栈划分序列。

可以发现合法序列划分之后，每一段形如：
$$
\{x,\{x/x-1\}\}
$$
其中 $\{x/x-1\}$ 代表只由 $x$ 和 $x-1$ 构成的串，可以为空。不同段的大值满足 $x<y<\dots<z$。将 $\{x,\{x/x-1\}\}$ 称为一个段。

## DP

考虑一个固定值 $a_i=v_i$。

它在自己的段中（设为 $\{x,\{x/x-1\}\}$）要么作为较小值 $x-1$，要么作为大值 $x$。因此设 $dp_{i,0}$ 表示 $a_i$ 在所在段中作为小值时的方案数，$dp_{i,1}$ 表示作为大值时的方案数，均针对前 $i$ 个位置。

## 转移

考虑 $a_i=v_i,\ a_j=v_j$，且不在同一个段。它们都可能作为所在段的小值或者大值。

先考虑都为大值的情况。设 $j-i-1=l$，即中间有 $l$ 个空位没有填。然后要在中间新建一些段。同时，$i$ 所在段可能在 $l$ 个空位里有一段后缀，$j$ 所在段可能还有一段前缀。

不妨考虑这两个前后缀都存在的情况。设新建的段有 $k$ 个，令 $v_j-v_i-1=s$，这是新建段大值的值域。

那么选择段大值有 $\binom{s}{k}$ 种方式。现在要将 $l$ 个空位划分成 $k+2$ 个非空段，其中 $2$ 表示 $i$ 的后缀和 $j$ 的前缀。方案数是 $\binom{l-1}{k+1}$。

然后考虑填数。注意到每个段的第一个数固定为较大值，剩下的数各有两种选择。$k+2$ 个段中，$i$ 的后缀不含段头，因此共有 $k+1$ 个段头，填数的方案即为 $2^{l-k-1}$。

因此方案数为：
$$
\sum_{k}\binom{s}{k}\binom{l-1}{k+1}2^{l-k-1}.
$$

$i,j$ 的前后缀含或不含共四种情况。除了上面这种，其余三种情况如下：

 含 $i$ 后缀，不含 $j$ 前缀：  
$$  
\binom{s}{k}\binom{l-1}{k}2^{l-k}.
$$

 不含 $i$ 后缀，含 $j$ 前缀：
$$
\binom{s}{k}\binom{l-1}{k}2^{l-k-1}.
$$
 均不含：
$$
\binom{s}{k}\binom{l-1}{k-1}2^{l-k}.
$$

若 $i$ 不是段内大值，则没有影响，只是 $s$ 的值域变了。若 $j$ 不是段内大值，则不但 $s$ 变化，还必须含 $j$ 所在段的前缀。类似讨论即可。

注意到所有 $k$ 的总和即 $\sum l$，枚举量为 $O(n)$。

剩下还有 $i,j$ 位于同一段的情况、$l=0$ 的情况，类似讨论即可。  
## Code.    
```cpp  
#include <bits/stdc++.h>
#define ll long long
#define mod 1000000007
using namespace std;

ll quick_pow(ll a, ll b) {
    ll ret = 1;
    while (b) {
        if (b & 1) {
            ret = ret * a % mod;
        }
        a = a * a % mod;
        b >>= 1;
    }
    return ret;
}

ll fac[5000006], facinv[5000006];
ll pw[5000006];
ll inv[5000006];
ll c[105], v[105];
ll n;
ll q;

void input() {
    fac[0] = 1;
    pw[0] = 1;
    inv[1] = 1;
    for (ll i = 1; i <= 5000000; i++) {
        fac[i] = fac[i - 1] * i % mod;
        pw[i] = pw[i - 1] * 2 % mod;
    }
    facinv[5000000] = quick_pow(fac[5000000], mod - 2);
    for (ll i = 4999999; i >= 0; i--) {
        facinv[i] = facinv[i + 1] * (i + 1) % mod;
        if (i) inv[i] = facinv[i] * fac[i - 1] % mod;
    }
    cin >> q >> n;
    for (ll i = 1; i <= n; i++) {
        cin >> c[i] >> v[i];
    }
}

ll zhs(ll a, ll b) {
    return fac[a] * facinv[b] % mod * facinv[a - b] % mod;
}

ll cacu(ll s, ll l, bool must) {
    if (l == 0) return 0;
    if (s < 0) return 0;

    ll ans = 0;

    {
        // 维护组合数 C(s, k)
        ll bsk = 1;
        for (ll k = 0; k + 1 <= min(l - 1, s + 1); k++) {
            ans = (ans + bsk * zhs(l - 1, k + 1) % mod * pw[l - k - 1]) % mod;
            bsk = bsk * inv[k + 1] % mod;
            bsk = bsk * (s - k) % mod;
        }
    }

    if (!must) {
        // 维护组合数 C(s, k)
        ll bsk = 1;
        for (ll k = 0; k <= min(l - 1, s); k++) {
            ans = (ans + bsk * zhs(l - 1, k) % mod * pw[l - k]) % mod;
            bsk = bsk * inv[k + 1] % mod;
            bsk = bsk * (s - k) % mod;
        }
    }

    {
        // 维护组合数 C(s, k)
        ll bsk = 1;
        for (ll k = 0; k <= min(l - 1, s); k++) {
            ans = (ans + bsk * zhs(l - 1, k) % mod * pw[l - k - 1]) % mod;
            bsk = bsk * inv[k + 1] % mod;
            bsk = bsk * (s - k) % mod;
        }
    }

    if (!must) {
        // 维护组合数 C(s, k)
        ll bsk = s;
        for (ll k = 1; k <= min(l, s); k++) {
            ans = (ans + bsk * zhs(l - 1, k - 1) % mod * pw[l - k]) % mod;
            bsk = bsk * inv[k + 1] % mod;
            bsk = bsk * (s - k) % mod;
        }
    }

    return ans;
}

ll dp[105][2];

void work() {
    // dp[i][0/1]：第 i 个已知点不是/是它所在段的最大值
    dp[1][1] = 1;

    for (ll i = 1; i < n; i++) {
        // 当前点是段头 -> 下一个点是段头
        dp[i + 1][1] = (dp[i + 1][1] + dp[i][1] * cacu(v[i + 1] - v[i] - 1, c[i + 1] - c[i] - 1, false)) % mod;

        // 当前点是段头 -> 下一个点不是段头
        dp[i + 1][0] = (dp[i + 1][0] + dp[i][1] * cacu(v[i + 1] + 1 - v[i] - 1, c[i + 1] - c[i] - 1, true)) % mod;

        // 当前点不是段头 -> 下一个点是段头
        dp[i + 1][1] = (dp[i + 1][1] + dp[i][0] * cacu(v[i + 1] - (v[i] + 1) - 1, c[i + 1] - c[i] - 1, false)) % mod;

        // 当前点不是段头 -> 下一个点不是段头
        dp[i + 1][0] = (dp[i + 1][0] + dp[i][0] * cacu(v[i + 1] + 1 - (v[i] + 1) - 1, c[i + 1] - c[i] - 1, true)) % mod;

        // 两个已知点属于同一段的情况
        if (v[i] == v[i + 1]) {
            dp[i + 1][0] = (dp[i + 1][0] + dp[i][0] * pw[c[i + 1] - c[i] - 1]) % mod;
            dp[i + 1][1] = (dp[i + 1][1] + dp[i][1] * pw[c[i + 1] - c[i] - 1]) % mod;
        }
        if (v[i] == v[i + 1] - 1) {
            dp[i + 1][1] = (dp[i + 1][1] + dp[i][0] * pw[c[i + 1] - c[i] - 1]) % mod;
        }
        if (v[i] == v[i + 1] + 1) {
            dp[i + 1][0] = (dp[i + 1][0] + dp[i][1] * pw[c[i + 1] - c[i] - 1]) % mod;
        }

        // 相邻已知点且后一个值变大，开启新段
        if (c[i + 1] == c[i] + 1) {
            if (v[i + 1] >= v[i] + 1) {
                dp[i + 1][1] = (dp[i + 1][1] + dp[i][1]) % mod;
            }
            if (v[i + 1] >= v[i] + 2) {
                dp[i + 1][1] = (dp[i + 1][1] + dp[i][0]) % mod;
            }
        }
    }

    cout << (dp[n][0] + dp[n][1]) % mod << "\n";
}

int main() {
    input();
    work();
}
```   
本文经过AI格式化，但其未参与内容写作
