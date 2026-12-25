开题观察数据范围，大概需要一个 $O(nV)$ 的做法。直接考虑 dp，设 $f_{i,j}$ 表示考虑完 $i+1,\dots,n$ 当前考虑到 $i$，最终使 $a_i=j$ 的最小代价。

考虑 $f_{i+1,k}$ 怎么转移过来，根据异或的性质，可以得到此时 $a_i$ 经过前面的操作后变成了 $a_i \oplus a_{i+1} \oplus k$，那么考虑操作与不操作两种情况，有转移：

$$f_{i,j}\leftarrow\min_{k\ge j} f_{i+1,k}+b_i \\
 f_{i,j}\leftarrow\min_{d\ge j} f_{i+1,d}(d=a_{i} \oplus a_{i+1} \oplus j)$$

 第一种转移显然可以通过预处理后缀最小值做到 $O(1)$ 那么这个 dp 总复杂度就是 $O(nV)$ 答案即 $\min f_{1,j}$。但是写完交上去你会发现会 WA 35pts。原因是操作中的 $y$ 可以取任意值，所以你操作完后的值域根本不是原 $\max a_i$ 可能会非常大，我们做法就炸了。

 但似乎还不是太炸？考虑如果不操作 $n$ 的话，那么最终值域就是 $a_n<2^{13}$ 可以套用上面的做法做到 $O(nV)$ 求解，问题转换为强制钦定 $a_n$ 操作，求答案。

 有一个显然的观察就是，操作的序列把原序列分成若干段，每一段异或一个相同的值后得到最终序列。然后由于我们此时不考虑值域的限制，所以只要求每一段内合法，经过调整操作后一定可以使得最终序列合法。

考虑设 $g_{i,j}$ 表示考虑完 $i+1,\dots,n$ 当前分的这一段异或的值为 $j$ 的最小代价，由于我们只关心能改变 $a_i$ 的 $j$，所以第二维是 $O(V)$ 的。转移是平凡的。容易做到时间复杂度 $O(nV)$。故我们就以 $O(nV)$ 的总复杂度解决了问题。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int N = 5007;
const int M = (1 << 14);
const int inf = 1e18;
int n, a[N], b[N], f[2][M], suf[M + 7];
inline void solve()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= n; i++)
        cin >> b[i];
    for (int i = 0; i < 2; i++)
        for (int j = 0; j < M; j++)
            f[i][j] = inf;
    f[n & 1][a[n]] = 0;
    for (int i = n - 1; i >= 1; i--)
    {
        int p = (i & 1);
        for (int j = 0; j < M; j++)
            f[p][j] = inf;
        suf[M] = inf;
        for (int j = M - 1; j >= 0; j--)
            suf[j] = min(suf[j + 1], f[p ^ 1][j]);
        for (int j = 0; j < M; j++)
        {
            f[p][j] = min(f[p][j], suf[j] + b[i]);
            int k = (a[i + 1] ^ a[i] ^ j);
            if (k >= j)
                f[p][j] = min(f[p][j], f[p ^ 1][k]);
        }
    }
    int res = inf;
    for (int j = 0; j < M; j++)
        res = min(res, f[1][j]);
    for (int i = 0; i < 2; i++)
        for (int j = 0; j < M; j++)
            f[i][j] = inf;
    for (int j = 0; j < M; j++)
        f[n & 1][j] = b[n];
    for (int i = n - 1; i >= 1; i--)
    {
        int p = (i & 1), mn = inf;
        for (int j = 0; j < M; j++)
            f[p][j] = inf;
        for (int j = 0; j < M; j++)
            mn = min(mn, f[p ^ 1][j]);
        for (int j = 0; j < M; j++)
        {
            if ((a[i] ^ j) <= (a[i + 1] ^ j))
                f[p][j] = min(f[p][j], f[p ^ 1][j]);
            f[p][j] = min(f[p][j], b[i] + mn);
        }
    }
    for (int j = 0; j < M; j++)
        res = min(res, f[1][j]);
    cout << res << "\n";
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin >> T;
    while (T--)
        solve();
}
```
:::
