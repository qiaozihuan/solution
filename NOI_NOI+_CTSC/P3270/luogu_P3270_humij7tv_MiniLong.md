简单容斥题，被搞了一中午，还是太菜了呜呜呜。

首先看到**恰好 $k$ 个**考虑二项式反演，设 $F(x)$ 为**钦定** $x$ 个数被碾压的方案数，则最后答案为 $\sum\limits_{i=k}^{n-1} (-1)^i \binom{i}{k} F(i)$。

考虑求出 $F(x)$，首先要在 $n-1$ 个数中选出这 $x$ 个数，方案是 $\binom{n-1}{x}$。

然后设 $g(i,u_i,r_i)$ 为在第 $i$ 个课程中，每个人最多分数最多为 $u$，且大于 $B$ 这个人的有 $n-r$ 个人。

因为 $u$ 很大，肯定不能直接枚举 $B$ 多少分，考虑到 $n$ 比较小，就直接枚举 $n$ 个人选了 $t$ 个不同的数，其中 $B$ 选了第 $p$ 大的。现在就要求 $r-1$ 个人都是前 $t-p$ 个数，$n-r+1$ 个人放到后 $p$ 个数，**且每个数至少有 $1$ 个人**。

那就转化成了一个经典模型，有 $x$ 个不同的小球，放到 $y$ 个不同盒子里，要求非空，方案数就是第二类斯特林数 ${x\brace y} y!$。

那么 $g(i,u_i,r_i)$ 就可以简单求出了，即 $\sum\limits_{t=1}^n \binom{u}{t} \sum\limits_{p=1}^t {n-r+1 \brace p} {r-1 \brace t - p} (p-1)!(t-p)!$

乘上 $(p-1)!$ 而不是 $p!$ 是因为我要强制钦定 $B$ 选的那个盒子是第 $p$ 大的。并且，**这里的 $g$ 其实是不完整的**，我们考虑了两边各自编号是不同的，还没考虑将除 $B$ 之外的 $n-1$ 个人分配给这两边，也就是少乘了个 $\binom{n-1}{r-1}$，但是**先不去管它**，因为如果这样做了那原本强制钦定的那些答案就不好分配了。

显然所有 $g(i,u_i,r_i)$ 是可以 $\Theta(n^2m)$ 简单预处理的，然后回到 $F(x)$。

现在就好做了，$F(x)=\binom{n-1}{x} \prod\limits_{i=1}^m g(i,u_i,r_i)\binom{n-1-x}{r_i - 1}$。现在就可以把 $g$ 不完整的空缺补上来，$\binom{n-1-x}{r_i - 1}$ 就是强制把 $x$ 放到后面 $p$ 个盒子后再分配编号的方案。

然后就做完了，$ans=\sum\limits_{i=k}^{n-1} (-1)^i \binom{i}{k} F(i)$，这部分复杂度是 $\Theta(nm)$ 的。

注意一些组合数值域比较大，直接循环求就行。

总复杂度 $\Theta(n^2m)$。

我还是太菜了呜呜呜。

```cpp
#include <bits/stdc++.h>
#define _rep(i, x, y) for(int i = x; i <= y; ++i)
#define _req(i, x, y) for(int i = x; i >= y; --i)
#define _rev(i, u) for(int i = head[u]; i; i = e[i].nxt)
#define pb push_back
#define fi first
#define se second
#define mst(f, i) memset(f, i, sizeof f)
using namespace std;
#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif
typedef long long ll;
typedef pair<int, int> PII;
namespace fastio{
    char ibuf[50007],*p1 = ibuf, *p2 = ibuf;
    #ifdef ONLINE_JUDGE
    #define get() p1 == p2 && (p2 = (p1 = ibuf) + fread(ibuf, 1, 50007, stdin), p1 == p2) ? EOF : *p1++
    #else
    #define get() getchar()
    #endif
    template<typename T> inline void read(T &t){
        T x = 0, f = 1;
        char c = getchar();
        while(!isdigit(c)){
            if(c == '-') f = -f;
            c = getchar();
        }
        while(isdigit(c)) x = x * 10 + c - '0', c = getchar();
        t = x * f;
    }
    template<typename T, typename ... Args> inline void read(T &t, Args&... args){
        read(t);
        read(args...);
    }
    template<typename T> void write(T t){
        if(t < 0) putchar('-'), t = -t;
        if(t >= 10) write(t / 10);
        putchar(t % 10 + '0');
    }
    template<typename T, typename ... Args> void write(T t, Args... args){
        write(t), putchar(' '), write(args...);
    }
    template<typename T> void writeln(T t){
        write(t);
        puts("");
    }
    template<typename T> void writes(T t){
        write(t), putchar(' ');
    }
    #undef get
};
using namespace fastio;
#define multitest() int T; read(T); _rep(tCase, 1, T)
namespace Calculation{
    const ll mod = 1e9 + 7;
    ll ksm(ll p, ll h){ll base = p % mod, res = 1; while(h){if(h & 1ll) res = res * base % mod; base = base * base % mod, h >>= 1ll;} return res;}
    void dec(ll &x, ll y){x = ((x - y) % mod + mod) % mod;}
    void add(ll &x, ll y){x = (x + y) % mod;}
    void mul(ll &x, ll y){x = x * y % mod;}
    ll sub(ll x, ll y){return ((x - y) % mod + mod) % mod;}
    ll pls(ll x, ll y){return ((x + y) % mod + mod) % mod;}
    ll mult(ll x, ll y){return x * y % mod;}
}
using namespace Calculation;
const int N = 105;
ll n, m, k, a[N], r[N], pw[N], inv[N], f[N][N];
ll C(ll n, ll m){
    if(n < m || m < 0) return 0;
    if(n == m || !m) return 1;
    ll res = 1;
    _rep(i, n - m + 1, n) res = res * i % mod;
    return res * inv[m] % mod;
}
ll g[N];
int main(){
    read(n, m, k), pw[0] = inv[0] = 1;
    _rep(i, 1, n) pw[i] = pw[i - 1] * i % mod, inv[i] = ksm(pw[i], mod - 2);
    _rep(i, 1, m) read(a[i]);
    _rep(i, 1, m) read(r[i]);
    f[0][0] = 1;
    _rep(i, 1, n){
        _rep(j, 1, n){
            f[i][j] = (j * f[i - 1][j] % mod + f[i - 1][j - 1]) % mod;
        }
    }
    _rep(j, 1, m){
        _rep(t, 1, n){
            ll o = C(a[j], t) % mod;
            _rep(p, 1, t){
                ll now = f[n - r[j] + 1][p] % mod * f[r[j] - 1][t - p] % mod;
                now = now * pw[p - 1] % mod * pw[t - p] % mod;
                now = now * o % mod;
                add(g[j], now);
            }
        }
    }
    ll ans = 0;
    _rep(i, k, n - 1){
        ll cur = C(n - 1, i) * C(i, k) % mod, op = (i - k & 1) ? (mod - 1) : 1;
        _rep(j, 1, m) mul(cur, g[j] * C(n - 1 - i, r[j] - 1) % mod);
        add(ans, op * cur % mod);
    }
    writeln(ans);
    return 0;
}
```
