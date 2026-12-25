挺有意思的小清新推式子加并查集题。

首先你需要先想到异或，$1$ 或 $3$ 个红色代表着如果把红色看成 $1$，蓝色看成 $0$，这四个点的异或和为 $1$。
于是对于 $(x, y)$，要求：
$$a_{x, y} \oplus a_{x - 1, y} \oplus a_{x, y - 1} \oplus a_{x - 1, y - 1}=1$$
$$a_{x - 1, y} \oplus a_{x - 2, y} \oplus a_{x - 1, y - 1} \oplus a_{x - 2, y - 1}=1$$
两个异或一下得到：
$$a_{x, y} \oplus a_{x - 2, y} \oplus a_{x, y - 1} \oplus a_{x - 2, y - 1}=0$$
同理
$$a_{x - 2, y} \oplus a_{x - 4, y} \oplus a_{x - 2, y - 1} \oplus a_{x - 4, y - 1}=0$$
再次异或得到：
$$a_{x, y} \oplus a_{x - 4, y} \oplus a_{x, y - 1} \oplus a_{x - 4, y - 1}=0$$
已知做下去得到：
$$a_{x, y} \oplus a_{x - 2k, y} \oplus a_{x, y - 1} \oplus a_{x - 2k, y - 1}=0$$
对于 $(x, y - 1)$，需要满足：
$$a_{x, y - 1} \oplus a_{x - 2k, y - 1} \oplus a_{x, y - 2} \oplus a_{x - 2k, y - 2}=0$$
再异或一下得到：
$$a_{x, y} \oplus a_{x - 2k, y} \oplus a_{x, y - 2} \oplus a_{x - 2k, y - 2}=0$$
再做下去得到：
$$a_{x, y} \oplus a_{x - 2k, y} \oplus a_{x, y - t} \oplus a_{x - 2k, y - t}=0$$

同理有：
$$a_{x, y} \oplus a_{x - t, y - 2k} \oplus a_{x, y - 2k} \oplus a_{x - t, y - 2k}=0$$
那么当 $x$ 为奇数时取 $k = \frac{x - 1}{2}, t = y - 1$ 得到：
$$a_{x, y} \oplus a_{x, 1} \oplus a_{1, y} \oplus a_{1, 1}=0$$
$y$ 为奇数时同理可得上面的式子。
$x, y$ 均为偶数是同理易推得
$$a_{x, y} \oplus a_{x, 1} \oplus a_{1, y} \oplus a_{1, 1}=1$$

推到这里，限制已经很强了，我们发现其实只要确定第一行，第一列就可以确定整个矩阵了，然后这些限制就是用来处理第一行/列之间的关系的，枚举 $a_{1, 1}$ 是 $0$ 还是 $1$ 然后跑带权并查集，最后答案即为 $2^{k-1}$，$k$ 为第一行/列的连通块个数。

详细解释下，$g_u$ 表示的是要求 $a_u \oplus fa_u = g_u$，所以你要求 $a_x \oplus a_y = t$，就相当于要求 $a_{fa_x} \oplus a_{fa_y} = t \oplus g_x \oplus g_y$，这里的 $fa_x, fa_y, g_x, g_y$ 都是路径压缩过后的。

::::success[code]
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
// typedef __int128 i128;
typedef pair<int, int> pii;
const int N = 2e5 + 10, mod = 1e9;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    cout << arg << ' ';
    dbg(args...);
}
namespace Loop1st {
int n, m, k, pw[N], fa[N], g[N], s[N], x[N], y[N], c[N], fl[2];
int find(int u) {
    if (u == fa[u]) return u;
    int t = find(fa[u]);
    g[u] ^= g[fa[u]];
    return fa[u] = t;
}
int solve(int st) {
    for (int i = 1; i <= n + m; i++) fa[i] = i, g[i] = 0;
    fa[1] = n + 1;
    for (int i = 1; i <= k; i++) {
        int u = find(x[i]), v = find(n + y[i]), t = c[i] ^ st ^ (x[i] % 2 == 0 && y[i] % 2 == 0);
        if (u != v) fa[u] = v, g[u] = t ^ g[x[i]] ^ g[n + y[i]];
        else if (t != (g[x[i]] ^ g[n + y[i]])) return 0;
    }
    int cnt = 0; for (int i = 1; i <= n + m; i++) if (find(i) == i) cnt++;
    return cnt >= 0 ? pw[cnt - 1] : 0;
}
void main() {
    cin >> n >> m >> k;
    pw[0] = 1;
    for (int i = 1; i < n + m; i++) pw[i] = (pw[i - 1] << 1) % mod;
    for (int i = 1; i <= k; i++) {
        cin >> x[i] >> y[i] >> c[i];
        if (x[i] == 1 && y[i] == 1) fl[c[i]] = 1, i--, k--;
    }
    int ans = 0;
    if (!fl[1]) ans = (ans + solve(0)) % mod;
    if (!fl[0]) ans = (ans + solve(1)) % mod;
    cout << ans << '\n';
}

}
int main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int T = 1;
    // cin >> T;
    while (T--) Loop1st::main();
    return 0;
}
```
::::


::::info[Bonus]
如果把题目中的 $1$ 或 $3$ 个改为恰好两个，题目会完全不同，但是也是一个结论题，大家可以思考一下，这里给出题解。
::::success[Solution]
[link](https://acm.hdu.edu.cn/showproblem.php?pid=6122)

考虑原条件的一个必要条件：每个 $2 \times 2$ 的矩形有 $2$ 蓝 $2$ 红，显然这个条件也是原条件的充分条件。这个条件非常强，启发我们可以用前一行推出下一行。

记红色为 $R$ 蓝色为 $B$ 那么考虑第一行有两种情况：

1. $RBRBRBRBR\cdots$ 即两两相异，那么下一行要么和这一行完全相同，要么完全相异。
2. $RBBRBRRBR\cdots$ 即存在一些位置相同，如果存在两个位置相同，那么下一行这两个位置一定和这一行相异，从而推出所有位置都与这一行相异，即有一个相同的位置就能推出下一行。

对于第一种情况，有冲突方案数为 $0$, 如果一行没有冲突那就只有一种方案，空行则有两种，所以方案数为 $2^{cnt}$, 其中 $cnt$ 为空行个数。

对于第二种情况，先将有涂色的列全部弄好，然后只考虑第一行即可，答案为空白格子的个数，最后要减去第一种里面统计过的（即 $RBRBRB\cdots$ 或 $BRBRBR\cdots$）。

时间复杂度 $\mathcal{O}(nm)$。


::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3 + 10, mod = 1e9 + 7;
typedef long long ll;
typedef pair<int, int> pii;
int n, m, vis[N];
char s[N][N];
int qpow(int a, int b) {
    int res = 1;
    for (; b; b >>= 1, a = 1ll * a * a % mod) if (b & 1) res = 1ll * res * a % mod;
    return res;
}
int calc1() {
    int cnt = 0;
    for (int i = 1; i <= n; i++) {
        bool odr = 0, odb = 0, evr = 0, evb = 0, flag = 1;
        for (int j = 1; j <= m; j++) {
            if (s[i][j] == 'R') {
                if (j & 1) {
                    if (!odb) odr = 1;
                    else return 0;
                } else {
                    if (!evb) evr = 1;
                    else return 0;
                }
                flag = 0;
            }
            if (s[i][j] == 'B') {
                if (j & 1) {
                    if (!odr) odb = 1;
                    else return 0;
                } else {
                    if (!evr) evb = 1;
                    else return 0;
                }
                flag = 0;
            }
        }
        if (flag) cnt++;
    }
    return qpow(2, cnt);
}
int calc2() {
    memset(vis, 255, sizeof vis);
    for (int j = 1; j <= m; j++) {
        for (int i = 1; i <= n; i++) {
            bool odr = 0, odb = 0, evr = 0, evb = 0;
            if (s[i][j] == 'R') {
                if (i & 1) {
                    if (!odb) odr = 1;
                    else return 0;
                } else {
                    if (!evb) evr = 1;
                    else return 0;
                }
                vis[j] = i & 1;
            } else if (s[i][j] == 'B') {
                if (i & 1) {
                    if (!odr) odb = 1;
                    else return 0;
                } else {
                    if (!evr) evb = 1;
                    else return 0;
                }
                vis[j] = !(i & 1);
            }
        }
    }
    int cnt = 0;
    bool odr = 0, odb = 0, evr = 0, evb = 0;
    for (int i = 1; i <= m; i++) {
        if (vis[i] == 1) {
            if (i & 1) odr = 1;
            else evr = 1;
        } else if (vis[i] == 0) {
            if (i & 1) odb = 1;
            else evb = 1;
        } else cnt++;
    }
    int d = 0;
    if (!odb && !evr) d++;
    if (!evb && !odr) d++;
    return (qpow(2, cnt) - d + mod) % mod;
}
int main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> (s[i] + 1);
    }
    cout << (calc1() + calc2()) % mod << '\n';
    return 0;
}
```
::::
