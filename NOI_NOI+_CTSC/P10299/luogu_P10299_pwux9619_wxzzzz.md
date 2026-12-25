### 思路

首先，令 $\forall 0\le i\le 1,1\le j\le n,a_{i,j}\gets a_{i,j}\times 2n-sum$，于是转化为划分成若干和为 $0$ 的块。

刻画和为 $0$ 的块：对于行内块 $[l,r]_t(t\in\{0,1\})$，需有 $s_{t,r}=s_{t,l-1}$；对于跨行块，令其在两行的右端点分别为 $r_0,r_1$，那么需有 $s_{0,r_0}+s_{1,r_1}=0$。

考虑设 $f_{i,j}$ 表示当 $(i,j)$ 属于一个已确定的最靠右的合法块时，前 $j$ 列最多的块数。有三种情况，图以 $i=0$ 为例：

1. $(i,j)$ 属于一个只跨越一行的合法块，且 $(i\oplus 1,j)$ 不属于已知合法块。

    ```
    ?????AAAA
    ?????????
    ```

    此时应从 $s_{i,k}=s_{i,j}$ 的 $k$ 之后划分。令 $p$ 为最大的 $k$，那么所有小于 $p$ 的 $k$ 记录的方案的扩展都记入了 $p$，因此只需从 $p$ 转移。

    而 $f_{i\oplus 1,p}$ 不能转移，因为 $(i\oplus 1,j)$ 所在块可能不合法。

    ```
    BBB??AAAA
    ?BBBB????
    ```

    此外，所有 $j'<p$ 的位置的 $f_{0,j'},f_{1,j'}$ 都可转移。

    ```
    ??BB?AAAA
    ?CCC?????
    ```

    一个容易误解的地方是该情况：

    ```
    ??BBBAAAA
    ???BBBB??
    ```

    该方案应当被计入 $f_{i\oplus 1,x}$（$x$ 是最右下的 `B` 的纵坐标）而不是 $f_{i,j}$，因为 $x$ 是一个比 $j$ 更靠右的确定的和为 $0$ 的块的右端点。

1. $(i,j)$ 属于一个跨越两行的合法块，且 $(i\oplus 1,j)$ 不属于已知合法块。

    ```
    ????AAAAA
    ??AAAA???
    ```

    应从所有满足 $s_{i\oplus 1,k}+s_{i,j}=0$ 的 $k$ 转移。同理，只需转移最大的 $k$，同样的，小于最大 $k$ 的 $f_{0/1,j'}$ 都可转移。

1. $(0,j),(1,j)$ 都属于已知合法块。

    该情况存在的条件为 $s_{0,j}=s_{1,j}$。

    第一种：

    ```
    ????AAAAA
    ?????BBBB
    ```

    处理方法：将该情况计入 $f_{1,j}$，实现时先转移 $f_{0,j}$，然后 $f_{0,j}\to f_{1,j}$。

    第二种：

    ```
    ??????AAA
    ???AAAAAA
    ```

    从所有 $j'<i$ 的 $f_{0/1,j'}$ 都可转移，所以这种状态在情况 $2$ 中已被计入 $f_{0/1,j}$。

最后，由于 $n$ 处一定是情况 $3$，答案为 $f_{1,n}$。

### 代码

```cpp
const ll N = 2e5 + 5, inf = 1e18;
ll n, g[N], s[2][N], f[2][N];
unordered_map<ll, ll> p[2];
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    ll sum = 0;
    cin >> n;
    for (ll t = 0; t < 2; t++)
        for (ll i = 1, x; i <= n; i++)
            cin >> x, s[t][i] = s[t][i - 1] + x * n * 2, sum += x;
    for (ll t = 0; t < 2; t++)
        for (ll i = 1; i <= n; i++)
            s[t][i] -= i * sum;
    p[0][0] = p[1][0] = 0;
    for (ll i = 1; i <= n; i++) {
        for (ll t = 0; t < 2; t++) {
            f[t][i] = -inf;
            if (p[t].count(s[t][i])) {
                ll pos = p[t][s[t][i]];
                MAX(f[t][i], f[t][pos] + 1);
                if (pos) MAX(f[t][i], g[pos - 1] + 1);
            }
            if (p[t ^ 1].count(-s[t][i])) {
                ll pos = p[t ^ 1][-s[t][i]];
                MAX(f[t][i], f[t ^ 1][pos] + 1);
                if (pos) MAX(f[t][i], g[pos - 1] + 1);
            }
            p[t][s[t][i]] = i;
        }
        g[i] = max(g[i - 1], max(f[0][i], f[1][i]));
    }
    cout << f[1][n] << '\n';
    return 0;
}
```
