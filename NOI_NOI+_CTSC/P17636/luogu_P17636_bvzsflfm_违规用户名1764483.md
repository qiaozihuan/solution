# 题目大意

给定一棵以 $1$ 为根的带点权树，和一个数 $k$，求对每个节点 $x$，取其子树中与其距离不超过 $k$ 的点的点权所构成的可重集，求其中任意两个数异或值的平方的和。

# 题目解法

我们进行按位考虑。

定义 $bit_{i, x}$ 为数 $x$ 在二进制下第 $i$ 位的值。

对于一对 $(a_i \oplus a_j)^2$，我们将其拆开，即 $(a_i \oplus a_j)^2 = \sum_{x = 0}^{30}\sum_{y = 0}^{30} 2^{i + j}[bit_{a_i, x} \neq bit_{a_j, x}][bit_{a_i, y} \neq bit_{a_j, y}]$。

这时我们发现 $x, y$ 具有对称性，所以我们可以将 $y$ 从 $x$ 开始枚举，这样可以优化一定的时间。

接着我们考虑按 $x, y$ 来统计。我们固定 $x, y$，则可以按它的第 $x$ 与 $y$ 位分成四类，即 $dp_{0, 0}, dp_{0, 1}, dp_{1, 0}, dp_{1, 1}$，其中 $dp_{u, v}$ 表示两个数的第 $x$ 与 $y$ 位分别是 $u$ 与 $v$。

我们所选的数对需要满足两个数在 $x$ 位和 $y$ 位上都不同，所以这样数对的数量是 $dp_{0, 0} \times dp_{1, 1} + dp_{1, 0} \times dp_{0, 1}$。

于是我们这个时候就可以用 $dp_{i, u, v}$ 来维护以 $i$ 为根的子树内，第 $x, y$ 位分别为 $u, v$ 的点权的数量。

这时我们来考虑维护 $i$ 的子树内与 $i$ 距离为 $k$ 的节点数。

我们可以想到，我们开始可以进行一次预处理，当我们访问到节点 $i$ 的时候，我们将 $i$ 在它祖先节点中与其距离为 $k$ 的节点中标价，当访问到其符合条件的祖先节点时，我们就将这些数删去。

那么这个题就差不多做完了，时间复杂度为 $\mathcal{O}(n \log^2 V)$。

# 代码

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
#ifdef __linux__
    #include <bits/extc++.h>
    #define getchar getchar_unlocked
    using namespace __gnu_cxx;
    using namespace __gnu_pbds;
#endif
#define int unsigned long long
#define lc (p << 1)
#define rc (p << 1 | 1)
#define pii pair<int, int>
#define pdd pair<double, double>
#define pss pair<string, string>
// #define ull unsigned int
#define push_back emplace_back
#define push emplace
#define min basic_operation :: my_min
#define max basic_operation :: my_max
#define abs basic_operation :: my_abs
#define chkmin basic_operation :: my_chkmin
#define chkmax basic_operation :: my_chkmax
#define sqrt sqrtl
#define double long double
#define all(x) (x).begin(), (x).end()
#define exall(x, n) (x) + 1, (x) + 1 + (n)
#define siz(x) ((int)(x).size())
#define rep(i, a, b) for (register int i = (a); i <= (b); ++i)
#define per(i, a, b) for (register int i = (a); i >= (b); --i)
#define rp(i, a, b) for (register int i = (a); i < (b); ++i)
#define pr(i, a, b) for (register int i = (a); i > (b); --i)
#define rtep(i, a, b, c) for (register int i = (a); i <= (b); i += (c))
#define pter(i, a, b, c) for (register int i = (a); i >= (b); i -= (c))
#define inl_force __attribute__((always_inline)) inline
#define fir first
#define sec second
using namespace std;
namespace basic_operation {
    template<typename Tp> inl_force Tp my_min(const Tp& x, const Tp& y) { return (x < y ? x : y); }
    template<typename Tp> inl_force Tp my_max(const Tp& x, const Tp& y) { return (x > y ? x : y); }
    template<typename Tp> inl_force Tp my_abs(const Tp& x) { return (x >= 0 ? x : -x); }
    template<typename Tp> inl_force void my_chkmin(Tp& x, const Tp& y) { x = min(x, y); }
    template<typename Tp> inl_force void my_chkmax(Tp& x, const Tp& y) { x = max(x, y); }
}
namespace FastIO {
    template<typename Tp> inl_force Tp input() {
        register Tp x = 0;
        register int f = 1;
        register char ch = getchar();
        while (!isdigit(ch)) {
            if (ch == EOF)  return 0;
            if (ch == '-')  f = -1;
            ch = getchar();
        }
        while (isdigit(ch)) {
            x = (x << 3) + (x << 1) + (ch ^ 48);
            ch = getchar();
        }
        return x * f;
    }
    template<typename Tp> inline void output(Tp x) {
        if (x < 0) {
            putchar('-');
            x = -x;
        }
        if (x > 9)  output(x / 10);
        putchar((x % 10) ^ 48);
    }
    template<typename Tp> inl_force void outputll(Tp x) { output(x); putchar(' '); }
    template<typename Tp> inl_force void outputln(Tp x) { output(x); putchar('\n'); }
    inl_force double double_input() { double x; scanf("%Lf", &x); return x;}
    inl_force void double_output(const double& x) { printf("%Lf", x); }
    inl_force char char_input() { return getchar(); }
    inl_force void char_output(const char& x) { putchar(x); }
    inl_force string string_input() { static char buf[1000005]; scanf("%s", buf); return string(buf); }
    inl_force void string_output(const string& s) { fputs(s.c_str(), stdout); }
    #define input() (input<int>())
} using namespace FastIO;
constexpr int N = 1e5 + 5;
int n, k, tmp, a[N], fa[N], dep[N], rec[N], ans[N], dp[N][2][2];
vector<int> G[N], del[N];
inl_force void add_val(const int& u, const int& v, const int& x, const int& y) {
    dp[u][0][0] += dp[v][0][0];
    dp[u][1][0] += dp[v][1][0];
    dp[u][0][1] += dp[v][0][1];
    dp[u][1][1] += dp[v][1][1];
    for (auto i : del[v])    --dp[u][(a[i] >> x) & 1][(a[i] >> y) & 1];
}
inline void dfs(int u) {
    dep[u] = dep[fa[u]] + 1;
    rec[dep[u]] = u;
    if (dep[u] > k)    del[rec[dep[u] - k]].push_back(u);
    for (auto v : G[u])    dfs(v);
}
inline void dfs(int u, int x, int y) {
    ++dp[u][(a[u] >> x) & 1][(a[u] >> y) & 1];
    for (auto v : G[u]) {
        dfs(v, x, y); add_val(u, v, x, y);
    }  tmp = dp[u][0][0] * dp[u][1][1] + dp[u][1][0] * dp[u][0][1];
    ans[u] += tmp << (x + y + (x != y));
}
signed main() {
#ifndef ONLINE_JUDGE
    freopen("problem.in", "r", stdin);
    freopen("problem.out", "w", stdout);
#endif
    register clock_t time = clock();
    n = input(), k = input();
    rep(i, 1, n)    a[i] = input();
    rep(i, 2, n) {
        fa[i] = input();
        G[fa[i]].push_back(i);
    } dfs(1);
    rep(i, 0, 30)    rep(j, i, 30) {
        memset(dp, 0, sizeof dp);
        dfs(1, i, j);
    }
    rep(i, 1, n)    outputln(ans[i]);
#ifndef ONLINE_JUDGE
    cerr << "\ntime: " << clock() - time << "ms\n";
#endif
    return 0;
}
```
::::
