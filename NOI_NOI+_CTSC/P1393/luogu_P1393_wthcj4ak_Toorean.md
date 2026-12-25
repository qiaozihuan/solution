> 给出串 $S$，生成长度为 $n$ 字符集大小为 $m$ 的字符串 $T$，求 $T$ 包含 $S$ 的概率。

设 $f_i$ 表示 $T$ 首次出现 $S$ 在 $T[i-\vert S\vert+1,i]$ 不考虑后面填的方案数，容易发现答案就是 $\sum\limits_{i=\vert S\vert}^{\vert T\vert}f_im^{n-i}$。

考虑如何求 $f_i$，先钦定 $[i-\vert S\vert+1,i]$ 段为 $S$，总方案有 $m^{i-\vert S\vert}$，据此进行容斥，下面考虑非法情况。

- 若在 $[1,i-\vert S\vert]$ 中出现了 $S$，剩下的位置随便填。即 $\sum\limits_{j=\vert S\vert}^{i-\vert S\vert}m^{i-\vert S\vert-j}$。

- 若在加上 $S$ 的某个前缀 $p$ 后组成了完整的 $S$。这个 $p$ 显然是 $S$ 的一个 border，设这个长度为 $j$，从 $\sum\limits_{\vert\operatorname{border}\vert=j}f_{i-\vert S\vert+j}$ 转移。

border 的个数是 $\mathcal O(n)$ 的，复杂度就是 $\mathcal O(n^2)$ 的。考虑以 border 理论优化。

Border 理论告诉我们，字符串 $S$ 的 border 长度形成 $\mathcal O(\log n)$ 个等差数列，枚举这么多种等差数列，用前缀和优化即可。

::::info[Code]

```cpp
#include <vector>
#include <iostream>

using ll = long long;

using namespace std;

const ll P = 998244353;
const int N = 2e5 + 10;

int n, m, len, lg2[N];
int a[N], nxt[N];
ll pw[N << 1], f[N], sum[N];
vector < vector <int> > seq;
vector <int> d;
vector < vector <ll> > presum;

ll qpow (ll base, ll k) {
    ll ret = 1;
    while (k) {
        if (k & 1) ret = ret * base % P;
        base = base * base % P;
        k >>= 1;
    }
    return ret;
}

ll inv (ll b) { return qpow (b, P - 2); }

int main (void) {

    scanf ("%d%d%d", &n, &m, &len);
    for (int i = 1; i <= len; i ++) scanf ("%d", a + i);
    pw[0] = 1; for (int i = 1; i <= n << 1; i ++) pw[i] = pw[i - 1] * m % P;
    for (int i = 2; i <= len; i ++) {
        int j = nxt[i - 1];
        while (j && a[j + 1] != a[i]) j = nxt[j];
        if (a[j + 1] == a[i]) nxt[i] = j + 1;
        lg2[i] = lg2[i / 2] + 1;
    }
    int j = nxt[len], lst = 1e9;
    while (j) {
        if (lg2[j] != lst) seq.push_back ({}), presum.push_back ({0}); 
        seq.back ().push_back (j);
        lst = lg2[j];
        j = nxt[j];
    }

    for (auto sb : seq) {
        if (sb.size () == 1) d.push_back (0);
        else d.push_back (sb[0] - sb[1]);
    }

    f[len] = 1; sum[len] = inv (pw[len * 2]);
    for (int i = 1; i < len; i ++) 
        for (auto& x : presum) x.push_back (0);
    for (auto& x : presum) x.push_back (1);

    auto getsum = [&](vector <ll>& sum, int l, int r, int d, int i) {
        if (!d) return sum[i - len + l];
        else return (sum[i - len + r] - sum[max (i - len + l - d, 0)] + P) % P;
    };

    ll ans = inv (pw[len]);
    for (int i = len + 1; i <= n; i ++) {
        ll rev = sum[i - len] * pw[i] % P;
        for (int j = 0; j < presum.size (); j ++) rev = (rev + getsum (presum[j], seq[j].back (), seq[j][0], d[j], i)) % P;
        f[i] = (pw[i - len] - rev + P) % P;
        for (int j = 0; j < presum.size (); j ++) {
            if (d[j]) presum[j].push_back ((presum[j][i - d[j]] + f[i]) % P);
            else      presum[j].push_back (f[i]);
        }
        
        sum[i] = (sum[i - 1] + f[i] * inv (pw[len + i]) ) % P;
        ans = (ans + f[i] * inv (pw[i])) % P;
    }

    printf ("%lld\n", ans);

    return 0;
}
```
::::
