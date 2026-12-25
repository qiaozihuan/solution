# Description
给定 $n,q$，回答 $q$ 次查询 $(l_1,r_1,l_2,r_2)$，求：

$$\Big(\sum_{i\in [l_1,r_1]}\sum_{j\in [l_2,r_2]} \gcd(i,j)\Big) \bmod (10^9+7)$$

$1\le n,q\le 3\times 10^5,1\le l_1\le r_1\le n,1\le l_2\le r_2\le n$

# Solution
由于 $\varphi *1=\operatorname{id}$，因此 $\gcd(i,j)=\sum_{d\mid i,d\mid j} \varphi(d)$，可差分后设前缀答案

$$f(N,M)=\sum_{d\ge 1}\varphi(d)\Big\lfloor\frac{N}{d}\Big\rfloor\Big\lfloor\frac{M}{d}\Big\rfloor$$

整除分块可以 $O(q\sqrt n)$ 但是常数非常大，显然过不了。考虑取阈值 $B$ 并根号分治：

- $d\le B$ 可以单次暴力 $O(B)$ 查询，复杂度 $O(qB)$。
- $d>B$ 时在格点 $(id,jd)$ 放权值 $\varphi(d)$ 则 $f(N,M)$ 就是 $[1,N]\times [1,M]$ 矩形和，点数 $\sum_{d>B}\Big\lfloor\frac{n}{d}\Big\rfloor^2=O(\frac{n^2}{B})$。

对于后面部分，可以挂在 $x=N$ 处扫描线，维护 $a(x,y)=\sum_{d>B,d\mid y}\varphi(d)\Big\lfloor\frac{x}{d}\Big\rfloor$ 则可以自然得到 $\sum _{z\le y} a(x,z)=\sum_{d>B} \varphi(d)\Big\lfloor\frac{x}{d}\Big\rfloor\Big\lfloor\frac{y}{d}\Big\rfloor$。

对于修改 $x-1\to x$，只有 $d>B,d\mid x$ 的 $\lfloor x/d\rfloor$ 位置加一，因此 $a(x-1,\cdot)\to a(x,\cdot)$ 只需给 $d,2d,\cdots$ 位置加 $\varphi(d)$ 即可。对于查询考虑 $O(1)- O(\sqrt n)$ 分块，维护每块的 tag 和散块和即可。

取 $B=O(n/\sqrt q)$ 得复杂度 $O(n\sqrt q+q\sqrt n)$，注意卡常，例如 $d\le B$ 部分的除法要转成浮点数乘法，$O(n^3)$ 级别的答案 `long long` 能存的下因此可以最后再取模。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b) {
    if (a < b) { a = b; return true; }
    return false;
}

template<class T>
bool chmin(T &a, const T &b) {
    if (a > b) { a = b; return true; }
    return false;
}

constexpr int MOD = 1e9 + 7, K = 9, B = 1 << K;
constexpr f8 EPS = 1e-15;
struct Query { int y, i, v, nxt; };

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    
    int n, q; cin >> n >> q;
    vector<int> phi(n + 1), pri;
    vector<bool> np(n + 1); phi[1] = 1;
    for (int i = 2; i <= n; i++) {
        if (!np[i]) { pri.push_back(i); phi[i] = i - 1; }
        for (int p : pri) {
            if (1LL * i * p > n) break;
            np[i * p] = 1;
            if (i % p == 0) { phi[i * p] = phi[i] * p; break; }
            phi[i * p] = phi[i] * (p - 1);
        }
    }
    vector<f8> inv(B + 1);
    for (int i = 1; i <= B; i++) inv[i] = (1 + EPS) / i;
    vector<i64> ans(q); vector<int> top(n + 1, -1);
    vector<Query> qry; qry.reserve(4 * q);
    auto hang = [&](int x, int y, int i, int v) {
        if (x <= B || y <= B) return;
        qry.push_back({y, i, v, top[x]});
        top[x] = (int)qry.size() - 1;
    };
    for (int i = 0; i < q; i++) {
        int l1, r1, l2, r2;
        cin >> l1 >> r1 >> l2 >> r2, l1--, l2--;
        for (int d = 1; d <= B; d++) {
            int c1 = int(r1 * inv[d]) - int(l1 * inv[d]);
            int c2 = int(r2 * inv[d]) - int(l2 * inv[d]);
            ans[i] += 1LL * phi[d] * c1 * c2;
        }
        hang(r1, r2, i, 1), hang(l1, r2, i, -1);
        hang(r1, l2, i, -1), hang(l1, l2, i, 1);
    }
    vector<int> hd(n + 1), nxt(n + 1);
    for (int d = B + 1; d <= n; d++) hd[d] = d;
    int blks = (n >> K) + 1;
    vector<i64> a(n + 1), tag(blks), pre(blks + 1);
    for (int x = B + 1; x <= n; x++) {
        for (int d = hd[x]; d; ) {
            int nx = nxt[d];
            for (int y = d; y <= n; y += d) a[y] += phi[d], tag[y >> K] += phi[d];
            if (x + d <= n) nxt[d] = hd[x + d], hd[x + d] = d;
            d = nx;
        }
        if (top[x] == -1) continue;
        for (int b = 0; b < blks; b++) pre[b + 1] = pre[b] + tag[b];
        for (int t = top[x]; t != -1; t = qry[t].nxt) {
            int y = qry[t].y, i = qry[t].i;
            int v = qry[t].v, b = y >> K; ans[i] += pre[b] * v;
            for (int j = b << K; j <= y; j++) ans[i] += a[j] * v; 
        }
    }
    for (int i = 0; i < q; i++) cout << ans[i] % MOD << '\n';
    
    return 0;
}
```
::::
