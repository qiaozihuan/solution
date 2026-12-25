# 题解

## 题目回顾

[题目传送门](https://www.luogu.com.cn/problem/P15220)。

给定一个 $N \times M$ 的矩形，有 $1 \times 1$、$1 \times 2$（可旋转放置）两种马卡龙，求将矩阵铺满的方案数。其中 $N \le 8$，$M \le 10^{18}$。

## 思路讲解

看到这个描述，显然考虑状压 DP。我们用集合 $S$ 表示某一列中已经被**覆盖**的行集合（即该列哪些行已经有马卡龙伸入或占满）。由于 $N \le 8$，集合可以用 $n$ 位二进制数编码。

设 $dp_{i,S}$ 为已经填满前 $i$ 列（即前 $i$ 列已经全部铺满），且第 $i+1$ 列的状态恰好为集合 $S$ 的方案数。那么有转移：

$$
dp_{i, S} = \sum_{T \subseteq \{0,\dots,n-1\}} dp_{i-1, T} \times \operatorname{ways}(T, S)
$$

其中 $\operatorname{ways}(T, S)$ 表示从上一列的状态 $T$ 出发，通过在当前列摆放 $1 \times 1$ 或 $1 \times 2$ 马卡龙，使得当前列变为状态 $S$ 的方案数。具体地，当前列中满足 $r \notin T$ 的行必须被新马卡龙覆盖；横放马卡龙会同时占据当前列和下一列的位置，即该行在下一列的状态 $S$ 中对应位为 $1$。

$\operatorname{ways}(T, S)$ 可以用 DFS 枚举当前列的空位摆放方式，复杂度为 $O(3^n)$。整体 DP 复杂度为 $O(M \times 2^n)$，显然超时，需要考虑优化。

注意到每一列的转移规则（从 $T$ 到 $S$）都是固定不变的，与列数 $i$ 无关。也就是说，我们实际上是在重复执行同一种线性变换：

$$
dp_{i+1} = dp_i \times \mathbf{Q}
$$

其中转移矩阵 $\mathbf{Q}$ 满足 $\mathbf{Q}_{S,T} = \operatorname{ways}(T,S)$。既然转移规则不变，且只是线性叠加，就可以利用矩阵快速幂，把 $O(M)$ 次循环压缩成 $O(\log M)$ 次矩阵乘法。

**正确性证明**：矩阵快速幂的正确性依赖于转移的线性性和不变性。因为 $dp_{i,S}$ 的每个值都是 $dp_{i-1,T}$ 中所有值的线性组合，且系数 $\operatorname{ways}(T, S)$ 与 $i$ 无关，所以可以用同一个矩阵的幂来表示经过任意列后的状态转移。

先求出 $\operatorname{ways}(T, S)$ 矩阵，设其为 $\mathbf{Q}$，则答案就是 $(\mathbf{Q}^M)_{\emptyset, \emptyset}$（空状态到空状态），求出即可通过。

## 代码实现

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <unordered_map>
#include <cstring>
#define r(x) x = read()
#define w(x) write(x)
using namespace std;
typedef unsigned long long ull;
typedef long long ll;
const int N = 10;
const int D = 270;
const int Mod = 1e9;
inline int read()
{
    int x = 0, f = 1;
    char c = getchar();
    while (c < '0' || c > '9')
    {
        if (c == '-')
            f = -1;
        c = getchar();
    }
    while (c >= '0' && c <= '9')
    {
        x = x * 10 + c - '0';
        c = getchar();
    }
    return x * f;
}
inline void write(int x)
{
    if (x < 0)
    {
        putchar('-');
        x = -x;
    }
    if (x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
}
struct Mtx
{
    int n, m;
    int a[D][D];
    Mtx() { memset(a, 0, sizeof a); }
    friend Mtx muiltply(const Mtx &b, const Mtx &c)
    {
        Mtx d;
        d.n = b.n, d.m = c.m;
        for (int i = 0; i < b.n; i++)
            for (int j = 0; j < b.m; j++)
                for (int k = 0; k < c.m; k++)
                    d.a[i][k] = (d.a[i][k] + 1ll * b.a[i][j] * c.a[j][k] % Mod) % Mod;
        return d;
    }
};
// 矩阵快速幂
inline Mtx fp(Mtx a, ll b)
{
    Mtx ans;
    ans.m = a.m, ans.n = a.n;
    for (ll i = 0; i < ans.n; i++)
        for (ll j = 0; j < ans.m; j++)
            ans.a[i][j] = (ll)(i == j);
    while (b)
    {
        if (b & 1)
            ans = muiltply(ans, a);
        a = muiltply(a, a);
        b >>= 1;
    }
    return ans;
}
ll n, m;
Mtx st;
inline void dfs(int row, int now, int nxt)
{
    if (row == n)
    {
        st.a[now][nxt]++;
        st.a[now][nxt] %= Mod;
        return;
    }
    if (row > n)
        return;
    if (now & (1 << (row)))
        dfs(row + 1, now, nxt);
    else
    {
        dfs(row + 1, now, nxt);
        dfs(row + 1, now, nxt | (1 << (row)));
        if (row + 1 < n && !(now & (1 << (row + 1))))
            dfs(row + 2, now, nxt);
    }
}
int main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> m;
    // 给矩阵赋初始值
    st.n = (1 << n);
    st.m = (1 << n);
    memset(st.a, 0, sizeof st.a);
    // dfs 求出 st 初始状态
    for (int i = 0; i < (1ll << n); i++)
        dfs(0, i, 0);
    st = fp(st, m);
    cout << st.a[0][0] % Mod;
    return 0;
}
