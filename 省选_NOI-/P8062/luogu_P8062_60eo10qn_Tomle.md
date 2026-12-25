考虑到普通的数位 dp 难以解决此问题，因为本题和 $B$ 比较大小的方式很奇怪。

然后我们有一种很朴素的思路，按位钦定。

考虑第 $p_1$ 位填的数 $<B_{p_{1}}$，那么其他位的数可以在满足没有“危险数对”的情况下乱填（显然此时怎么填，大小都不会超过 $B$）。

如果第 $p_1$ 位填的数 $=B_{p_{1}}$，那么接着考虑第 $p_2$ 位。如果第 $p_2$ 位填的数 $<B_{p_2}$，那么 $p_3\sim p_n$ 位也可以随便填。

同理，我们可以钦定每一个 $k$ 及其位置上的值 $a_{p_k}$，满足 $a_{p_k}<B_{p_k},\forall_{i<k},a_{p_i}=B_{p_i}$，计算此时的答案。

但最后我们还漏掉了 $a=B$ 的情况，由于 $B$ 为帅气数，所以这种情况也会有 $1$ 的贡献。

上面只是整体的一个思路，考虑“乱填”的方案数如何计算。枚举 $k$ 时，有 $k$ 位是固定的，它会将整个数分割成 $(k+1)$ 块，我们分别对着 $(k+1)$ 块算方案数，然后乘起来。

假如某一块左右的数字分别是 $x,y$（不是左右端点，对于 $[l,r]$ 而言是 $x=a_{l-1},y=a_{r+1}$），那么这一块还要满足 **$x$ 和块首数字不是“危险数对”**，并且 **$y$ 和块尾数字不是“危险数对”**。

这也是容易的。

考虑设计 dp，$f_{x,y,i}$ 表示首位为 $x$，尾位为 $y$，长度为 $i$ 的方案数，随便转移一下就行。

但这样还是 $O(n^2)$ 的，原因是对每个 $k$ 都枚举了每一块。

考虑维护一个 $F$，表示所有块方案数的乘积，$k\gets k+1$ 时，块的变化是一块分割为两块。由于是模意义，我们可以将乘积乘上原来块的方案数的逆元，在乘上新的两块的方案数。

有一些细节不想说了，看代码吧。

（可能会有某段方案数取模 $=0$？感觉很难构造，如果有的话还要维护 $0$ 的个数）

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 400005, mod = 1e9 + 7;

int n, p[N], q[N], m, chk[4][4], f[4][N][4], pr[N], sf[N];
char ss[N];
int a[N];

int calc(int n, int l, int r) {
    if (!n) return !chk[l][r];
    if (!r) return (0ll + calc(n - 1, l, 1) + calc(n - 1, l, 2) + calc(n - 1, l, 3)) % mod;
    return f[l][n + 1][r];
}
int qpw(int a, int b) {
    int R = 1;
    for (; b; b >>= 1) {
        if (b & 1) R = 1ll * R * a % mod;
        a = 1ll * a * a % mod;
    }
    return R;
}
int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> p[i], q[p[i]] = i;
    cin >> m;
    while (m--) {
        int c1, c2;
        while (isspace(c1 = getchar()));
        while (isspace(c2 = getchar()));
        chk[c1 ^ 48][c2 ^ 48] = 1;
    }
    cin >> ss + 1;
    for (int i = 1; i <= n; i++) a[i] = ss[i] ^ 48;
    for (int i = 0; i <= 3; i++) {
        if (i) f[i][0][i] = 1;
        else f[i][1][1] = f[i][1][2] = f[i][1][3] = 1;
        for (int j = i ? 1 : 2; j <= n + 1; j++) {
            for (int k = 1; k <= 3; k++) {
                for (int l = 1; l <= 3; l++) {
                    if (!chk[k][l]) f[i][j][l] = (f[i][j][l] + f[i][j - 1][k]) % mod;
                }
            }
            // for (int k = 1; k <= 3; k++) cout << i << " " << j << " " << k << " " << f[i][j][k] << endl;
        }
    }
    for (int i = 1; i <= n; i++) sf[i] = n + 1;
    stack <int> stk;
    for (int i = 1; i <= n; i++) {
        while (stk.size() && q[i] < q[stk.top()]) {
            sf[stk.top()] = i, stk.pop();
        }
        if (stk.size()) pr[i] = stk.top();
        stk.push(i);
    }
    int ans = 0, fac = calc(n, 0, 0);
    // cout << fac << endl;
    for (int I = 1; I <= n; I++) {
        int i = p[I];
        int x = pr[i], y = sf[i];
        // cout << i << " " << x << " " << y << endl;
        fac = 1ll * fac * qpw(calc(y - x - 1, a[x], a[y]), mod - 2) % mod;
        // cout << fac << endl;
        for (int j = 1; j < a[i]; j++) {
            if (i - x == 1 && chk[a[x]][j] || y - i == 1 && chk[j][a[y]]) continue;
            // cout << i << "  " << j << "  " << calc(i - x - 1, a[x], j) << " " << calc(y - i - 1, j, a[y])<< endl;
            // cout << i << "    " << j << "    "  << 1ll * fac * calc(i - x - 1, a[x], j) % mod * calc(y - i - 1, j, a[y]) % mod << endl;
            ans = (ans + 1ll * fac * calc(i - x - 1, a[x], j) % mod * calc(y - i - 1, j, a[y])) % mod;
        }
        if (i - x == 1 && chk[a[x]][a[i]] || y - i == 1 && chk[a[i]][a[y]]) {
            cout << ans;
            return 0;
        }
        fac = 1ll * fac * calc(i - x - 1, a[x], a[i]) % mod * calc(y - i - 1, a[i], a[y]) % mod;
    }
    ++ans %= mod;
    cout << ans;
}
```
