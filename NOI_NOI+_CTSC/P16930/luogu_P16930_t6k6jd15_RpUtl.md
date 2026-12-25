拜谢楼上大神，但是我是 poly 菜鸡，所以我觉得这是一个很适合给萌新练手的形式幂级数的题目。

## 转化

首先 $E^2-O^2$ 不是很好处理，但是可以变成 $(E+O)(E-O)$。

前者是任意选 $k$ 个点的方案数，后者相当于给每种方案都带上了一个系数，然后求所有方案系数之和，即设选出的点集为 $S$，则一个方案的系数为 $(-1)^{\sum_{v\in S}a_v}$。

## Part 1

先考虑求出前半部分，这部分较为简单；直接处理比较困难，因为不在同一个连通块的点的选择不互相影响，可以先对每一个连通块求出答案，然后再背包合并。

考虑对一个连通块构造一个多项式 $F(x)$，其中 $[x^i]F(x)$ 表示选出 $i$ 个点的方案数。看到路径奇偶性相关，很难不想到二分图。考虑对于一个连通块：

- **若该连通块不是二分图**。

任意两个点都有一条奇数路径，说明我们至多选择一个点。

设这个连通块有 $c$ 个点，选择 $0$ 个点方案数为 $1$，选择一个点的方案数为 $c$，有 $F(x)=1+cx$。

- **若该连通块是二分图**。

显然，只有黑白染色后异色点之间存在奇数路径，记连通块中黑色点有 $c_0$ 个，白色点有 $c_1$ 个。

若选择 $0$ 个点，方案数为 $1$。

若选择 $i$ 个黑点，方案数为 $\binom{c_0}{i}$。

若选择 $i$ 个白点，方案数为 $\binom{c_1}{i}$。

综合下来，一个比较简洁的构造方式是 $F(x)=(1+x)^{c_0}+(1+x)^{c_1}-1$，最后的减一是因为 $0$ 次项的系数在黑点和白点两个部分都算了，需要去重。

## Part 2

这一部分，不仅需要在系数中表示方案数，更要带上容斥的系数。还是构造多项式。

- **若该连通块不是二分图**。

还是一个连通图只能选择一个点。

设这个连通块有 $c$ 个点，其中有 $c_1$ 个点为奇数点权，有 $c_0$ 个点为偶数点权。

选择 $0$ 个点方案数为 $1$。

选择一个奇点权的点的方案数为 $c_1$，系数均为 $-1$。

选择一个偶点权的点的方案数为 $c_0$，系数均为 $1$。

综上得出 $F(x)=1+(c_0-c_1)x$。

- **若该连通块是二分图**。

黑白染色，要么选择黑点，要么选择白点。两个部分分开考虑最后加起来即可构造多项式。以选择黑点为例子。设黑点中有 $c_1$ 个点为奇数点权，有 $c_0$ 个点为偶数点权。

设选择 $i$ 个黑色偶点，方案数为 $\binom{c_0}{i}$，系数均为 $1$。

若选择 $i$ 个黑色偶点，方案数为 $\binom{c_1}{i}$。系数取决于 $i$ 的奇偶性，为 $(-1)^i$。

综上可以得出这部分是 $(1+x)^{c_0}(1-x)^{c_1}$。

设 $c_{0/1,0/1}$ 表示(黑/白)(奇/偶)点的个数，则有 $F(x)=(1+x)^{c_{0,0}}(1-x)^{c_{0,1}}+(1+x)^{c_{1,0}}(1-x)^{c_{1,1}}-1$。

## Part 3

结束了？

其实我们最后要把这一堆多项式全部乘起来，必须要用 NTT 优化，如果乘的方法不对，很有可能写假。因为本题每个连通块的多项式次数可能大于 $1$，只是保证次数之和不超过 $n$。

貌似有两种方法：第一种是分治乘，求出左半边多项式的乘积和右半边多项式的乘积，然后再乘起来，但是，这种方法在次数均为 $1$ 的情况下是我会证的，所以我并不是很了解这种做法的复杂度。楼上大神声称这是 $O(n\log^2 n)$ 的，感兴趣的可以证明一下。

第二种方法是合并果子，每次选择次数最小的两个多项式相乘，~~这个做法的复杂度我也不是很明白~~，不过好像有人严格证明过复杂度上限为 $O(n\log^2 n)$，所以我就写了这个。

::::info[Code]

这份代码很大程度参考了楼上的哪一份。

多项式的封装可能常数比较大，如果被卡了可以换一份。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod = 998244353;
const int N = 3e5 + 10;
int n, m, k, vis[N], col[N], a[N];
vector<int>G[N];
namespace P { 
    const int g = 3;
    const int gi = 332748118;
    using poly = vector<ll>;
    
    ll qpow(ll a, ll b) {
        ll res = 1;
        while (b) {
            if (b & 1) {
                res = res * a % mod;
            }
            a = a * a % mod;
            b >>= 1;
        }
        return res;
    }

    vector<int> rev;
    vector<ll> rt;

    void build_ntt(int n) {
        if ((int)rev.size() != n) {
            rev.resize(n);
            for (int i = 0; i < n; i++) {
                rev[i] = (rev[i >> 1] >> 1) | ((i & 1) ? (n >> 1) : 0);
            }
        }
        static int old_n = 1;
        if (n <= old_n) return;
        rt.resize(n);
        for (int mid = old_n; mid < n; mid <<= 1) {
            ll wn = qpow(g, (mod - 1) / (mid << 1));
            rt[mid] = 1;
            for (int i = 1; i < mid; i++) {
                rt[mid + i] = rt[mid + i - 1] * wn % mod;
            }
        }
        old_n = n;
    }

    void ntt(poly& a, bool inv) {
        int n = a.size();
        build_ntt(n);
        for (int i = 0; i < n; i++) {
            if (i < rev[i]) {
                swap(a[i], a[rev[i]]);
            }
        }
        for (int mid = 1; mid < n; mid <<= 1) {
            for (int i = 0; i < n; i += mid << 1) {
                for (int j = 0; j < mid; j++) {
                    ll x = a[i + j];
                    ll y = a[i + j + mid] * rt[mid + j] % mod;
                    a[i + j] = x + y >= mod ? x + y - mod : x + y;
                    a[i + j + mid] = x < y ? x - y + mod : x - y;
                }
            }
        }
        if (inv) {
            reverse(a.begin() + 1, a.end());
            ll invn = qpow(n, mod - 2);
            for (auto& v : a) {
                v = v * invn % mod;
            }
        }
    }

    void trim(poly& f) {
        while (!f.empty() && f.back() == 0) {
            f.pop_back();
        }
    }

    int deg(const poly& f) {
        return f.empty() ? -1 : (int)f.size() - 1;
    }

    poly cut(poly f, int k) {
        if ((int)f.size() > k + 1) {
            f.resize(k + 1);
        }
        trim(f);
        return f;
    }

    poly add(const poly& a, const poly& b) {
        poly res(max(a.size(), b.size()), 0);
        for (int i = 0; i < (int)a.size(); i++) {
            res[i] = a[i];
        }
        for (int i = 0; i < (int)b.size(); i++) {
            res[i] += b[i];
            if (res[i] >= mod) res[i] -= mod;
        }
        trim(res);
        return res;
    }

    poly mul(const poly& a, const poly& b) {
        if (a.empty() || b.empty()) return {};
        if (a.size() * b.size() <= 64) {
            poly res(a.size() + b.size() - 1, 0);
            for (int i = 0; i < (int)a.size(); i++) {
                for (int j = 0; j < (int)b.size(); j++) {
                    res[i + j] = (res[i + j] + a[i] * b[j]) % mod;
                }
            }
            trim(res);
            return res;
        }
        int n = a.size(), m = b.size();
        int len = 1;
        while (len < n + m - 1) {
            len <<= 1;
        }
        poly A = a, B = b;
        A.resize(len), B.resize(len);
        ntt(A, false), ntt(B, false);
        for (int i = 0; i < len; i++) {
            A[i] = A[i] * B[i] % mod;
        }
        ntt(A, true);
        A.resize(n + m - 1);
        trim(A);
        return A;
    }

    vector<ll> fac, invfac;

    void preC(int n) {
        fac.resize(n + 1);
        invfac.resize(n + 1);
        fac[0] = 1;
        for (int i = 1; i <= n; i++) {
            fac[i] = fac[i - 1] * i % mod;
        }
        invfac[n] = qpow(fac[n], mod - 2);
        for (int i = n - 1; i >= 0; i--) {
            invfac[i] = invfac[i + 1] * (i + 1) % mod;
        }
    }

    ll C(int n, int k) {
        if (k < 0 || k > n) {
            return 0;
        }
        return fac[n] * invfac[k] % mod * invfac[n - k] % mod;
    }

    poly get1(int n) {
        poly f(n + 1);
        for (int i = 0; i <= n; i++) {
            f[i] = C(n, i);
        }
        return f;
    }

    poly get2(int n) {
        poly f(n + 1);
        for (int i = 0; i <= n; i++) {
            ll val = C(n, i);
            f[i] = (i & 1) ? (val ? mod - val : 0) : val;
        }
        return f;
    }
}
struct work {
    vector<P::poly>w;
#define pii pair<int,int>
#define mp make_pair
    priority_queue<pii, vector<pii>, greater<pii>>q;
    int now = 0;
    void push(P::poly &f) {
        w.push_back(f);
        q.push(mp(P::deg(f), now++));
    }
    ll solve() {
        while (q.size() > 1) {
            int x = q.top().second;
            q.pop();
            int y = q.top().second;
            q.pop();
            w[x] = P::mul(w[x], w[y]);
            q.push(mp(P::deg(w[x]), x));
        }
        int x = q.top().second;
        if (w[x].size() <= k) {
            return 0;
        } else {
            return w[x][k];
        }
    }
#undef pii
#undef mp
} H1, H2;
vector<int>vec;
void add(int x, int y) {
    G[x].push_back(y);
}
void dfs1(int x) {
    vec.push_back(x);
    vis[x] = 1;
    for (auto y : G[x]) {
        if (!vis[y]) {
            dfs1(y);
        }
    }
    return;
}
bool dfs2(int x, int c) {
    col[x] = c;
    for (auto y : G[x]) {
        if (col[y] != -1) {
            if (col[y] == col[x]) {
                return 1;
            }
        } else {
            if (dfs2(y, c ^ 1)) {
                return 1;
            }
        }
    }
    return 0;
}
int main() {
    scanf("%d %d %d", &n, &m, &k);
    for (int i = 1; i <= n; i++) {
        col[i] = -1;
        scanf("%d", a + i);
        a[i] &= 1;
    }
    for (int i = 1, u, v; i <= m; i++) {
        scanf("%d %d", &u, &v);
        add(u, v), add(v, u);
    }
    P::preC(n);
    for (int i = 1; i <= n; i++) {
        if (!vis[i]) {
        	vec.clear();
            dfs1(i);
            int isok = dfs2(i, 1);
            int cnt[2][2] = {{0, 0}, {0, 0}};
            P::poly tmp;
            if (isok) {
                for (auto v : vec) {
                    cnt[0][a[v]]++;
                }
                tmp = {1ll, cnt[0][1] + cnt[0][0]}, H1.push(tmp); 
                tmp = {1ll, cnt[0][0] - cnt[0][1]}, H2.push(tmp); 
            } else {
                for (auto v : vec) {
                    cnt[col[v]][a[v]]++;
                }
                tmp = P::add(P::get1(cnt[0][0] + cnt[0][1]), P::get1(cnt[1][0] + cnt[1][1]));
                tmp[0]--, H1.push(tmp);
                tmp = P::add(P::mul(P::get1(cnt[0][0]), P::get2(cnt[0][1])), P::mul(P::get1(cnt[1][0]), P::get2(cnt[1][1])));
                tmp[0]--, H2.push(tmp);
            }
        }
    }
    ll v1 = H1.solve(), v2 = H2.solve();
    printf("%lld\n", v1 * v2 % mod);
    return 0;
}
```

::::

如有错误，请指出。
