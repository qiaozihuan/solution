## Part I 权转方案计数

权转方案，$\sum cnt_{i}^2$ 实际上是选出两条长度为 $l$ 的同色链的方案数。

那我就去钦定两条同色链，剩下图的颜色就可以随便填。

因此若两条链重合了 $c$ 个点，那么整个图的颜色填涂加上链的颜色填涂的方案数即为 $k^{n-2l+c+1}$ 种。

容易发现，$k^{n-2l+c+1}=k^{n-2l+1} \times k^{c}$。

因此，现在我们要统计的是图上有两条长度为 $l$ 的同色链，**恰好**重叠了 $c$ 个点的方案数。

## Part II 二项式反演

由于是恰好，自然的想到二项式反演将问题转化为**钦定**。

因此，这个时候我们算图上有两条长度为 $l$ 的同色链，**钦定**重叠了 $c$ 个点的方案数就好了。

## Part III DP 计数

拓扑排序后，使用计数 DP，设 $f_{u,c,l1,l2}$ 为目前重叠点为 $u$，已经钦定了 $c$ 个重叠点，一条链长度为 $l1$，另一条长度为 $l2$ 的方案数。则可以枚举 $v$ 表示下一个重叠点，$t1,t2$ 表示链的扩展量，转移到 $f_{v,c+1,l1+t1,l2+t2}$，对应的系数是 $to_{u,v,t1}\times to_{u,v,t2}$，$to_{u,v,p}$ 表示 $u$ 到 $v$ 经过 $p$ 条边的方案数。

计算初始状态 $f_{v,1,l1,l2}$ 需要用到 $ed_{u,p-1}$ 表示以 $u$ 结束经过 $p-1$ 条边的方案数。

同样的，最后计算答案，$f_{u,c,l1,l2}$ 需要用到 $st_{u,l-l1},st_{u,l-l2}$ 表示以 $u$ 开头，经过 $l-l1/l-l2$ 条边的方案数。

$st,ed$ 可以通过 $to$ 来 $O(n^2l)$ 计算，$to$ 的计算是 $O(n^3l)$ 的。

DP 过程是 $O(n^2l^5)$ 的。

总复杂度 $O(n^2l^5+n^3l)$。

## Part IV 分步转移优化

考虑转移的过程中，我们枚举了 $t1,t2$，以此获得结尾的状态 $f_{v,c+1,l1+t1,l2+t2}$ 以及系数 $to_{u,v,t1},to_{u,v,t2}$。

由于两个系数相对独立，因此，我们先枚举 $l1,l2,t1,v,c$，然后从 $f_{u,c,l1,l2}$ 转移到 $g_{v,c,l1+t1,l2}$，并乘上系数 $to_{u,v,t1}$。

再枚举 $l1+t1,l2,t2,v,c$，然后从 $g_{v,c,t1+l1,l2}$ 转移到 $f_{v,c+1,l1+t1,l2+t2}$，并乘上系数 $to_{u,v,t2}$。

此时 DP 的总复杂度变成了 $O(n^2l^4)$.

## Part V 优化统计维度进入方案

可以发现，状态中的 $c$ 全为了最后反演后乘上 $k^{c}$。

如果我能在转移过程中就完成了反演加乘 $k^{c}$ 的工作，就可以省掉状态 $c$ 这一维。

考虑 $f(i)$ 对最后答案的贡献。

$$
\begin{aligned}
f'(i)&=\sum_{j=i}^{l} {j \choose i} (-1)^{j-i} f(j)\\
\sum_{i=0}^{l}k^{i}f'(i)&=\sum_{i=0}^{l} \sum_{j=i}^{l} {j \choose i} (-1)^{j-i}k^{i} f(j)\\

&=\sum_{j=0}^{l} f(j)\sum_{i=0}^{j} {j\choose i}(-1)^{j-i}k^{i} \\

&=\sum_{j=0}^{l} f(j)(k-1)^{j}\
\end{aligned}
$$

最后一步变换是二项式定理。

因此，我们在 $f$ 的计算中，每次跳转到下一个重合点，都乘上 $(k-1)$ 的系数即可。

## 代码

卡常，注意循环枚举顺序应该符合数组维度顺序。

```cpp
//朝武芳乃天下第一Ciallo～(∠・ω< )⌒☆
#include <bits/stdc++.h>
#define upp(a, x, y) for (int a = x; a <= y; a++)
#define dww(a, x, y) for (int a = x; a >= y; a--)
#define pb(x) push_back(x)
#define endl '\n'
#define x first
#define y second
#define PII pair<int, int>
using namespace std;
const int N = 305, M = 21, X = 998244353;
int f[N][M][M], g[N][M][M];
int to[N][N][M];
int st[N][M], ed[N][M], din[N];
vector<PII> e[N];
int n, kk, l, m, ans, cnt;
int ord[N];
inline int qmi(int x, int y) {
    int res = 1;
    while (y) {
        if (y & 1) res = 1ll * res * x % X;
        x = 1ll * x * x % X, y >>= 1;
    }
    return res;
}
inline int modd(int &x) {
    if (x >= 1e9) x -= X;
    return x;
}
void solve() {
    cin >> n >> n >> kk >> l >> m;
    upp(i, 1, m) {
        int x, y, z;
        cin >> x >> y >> z;
        e[x].push_back({y, z});
        din[y]++;
    }
    queue<int> qq;
    upp(i, 1, n) if (!din[i]) qq.push(i);
    while (qq.size()) {
        auto iter = qq.front();
        ord[++cnt] = iter;
        qq.pop();
        for (auto i : e[iter]) {
            if (--din[i.x] == 0) {
                qq.push(i.x);
            }
        }
    }
    double noww = clock();
    upp(i, 1, n) {
        int u = ord[i];
        to[u][u][0] = 1;
        upp(j, i, n) {
            int v = ord[j];
            upp(k, 0, l - 1) {
                if (!to[u][v][k]) continue;
                for (auto iter : e[v]) {
                    modd(to[u][iter.x][k + 1] +=
                         1ll * to[u][v][k] * iter.y % X);
                }
            }
        }
    }
    upp(i, 1, n) {
        upp(j, 1, n) {
            upp(k, 0, l - 1) {
                if (!to[i][j][k]) continue;
                modd(st[i][k] += to[i][j][k]);
                modd(ed[j][k] += to[i][j][k]);
            }
        }
    }
    upp(i, 1, n) {
        int u = ord[i];
        upp(j, 1, l) {
            if (!ed[u][j - 1]) continue;
            upp(k, 1, l) {
                if (!ed[u][k - 1]) continue;
                modd(f[u][j][k] +=
                     1ll * ed[u][j - 1] * ed[u][k - 1] % X * (kk - 1) % X);
            }
        }
        memset(g, 0, sizeof g);

        upp(p, i + 1, n) {
            int v = ord[p];
            upp(j, 1, l) {
                upp(k, 1, l) {
                    if (!f[u][j][k]) continue;
                    upp(t1, 1, l - j) {
                        if (!to[u][v][t1]) continue;
                        modd(g[v][j + t1][k] +=
                             1ll * f[u][j][k] * to[u][v][t1] % X);
                    }
                }
            }
        }

        upp(p, i + 1, n) {
            int v = ord[p];
            upp(j, 1, l) {
                upp(k, 1, l) {
                    if (!g[v][j][k]) continue;
                    upp(t2, 1, l - k) {
                        if (!to[u][v][t2]) continue;
                        modd(f[v][j][k + t2] += 1ll * g[v][j][k] *
                                                to[u][v][t2] % X * (kk - 1) %
                                                X);
                    }
                }
            }
        }
    }
    upp(i, 1, n) upp(j, 1, n) modd(ans += to[i][j][l - 1]);
    ans = qmi(ans, 2);
    upp(i, 1, n) {
        upp(j, 1, l) {
            if (!st[i][l - j]) continue;
            upp(k, 1, l) {
                if (!f[i][j][k]) continue;
                if (!st[i][l - j]) continue;
                modd(ans +=
                     1ll * f[i][j][k] * st[i][l - j] % X * st[i][l - k] % X);
            }
        }
    }
    if (n - 2 * l + 1 < 0)
        (ans = 1ll * ans * qmi(qmi(kk, X - 2), -(n - 2 * l + 1)) % X);
    else
        (ans = 1ll * ans * qmi(kk, n - 2 * l + 1) % X);
    cout << ans << endl;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int tt = 1;
    while (tt--) solve();
    return 0;
}
```
