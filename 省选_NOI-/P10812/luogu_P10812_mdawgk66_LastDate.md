这题难点不是在于设状态吗。。设 $f_{i,j}$ 表示当前在 $i$ 位置，上一次在 $j$ 位置 的不同方案数 ~~（状态居然设了二十分钟）~~ 但是这个 dp 显然不好转移。然后挖掘性质发现加一操作后面要么继续加一，要么跳因子。因此枚举加一到哪里然后枚举因子跳下去。可以惊人的发现此时 dp 图为 DAG，可以直接暴力转移。

因此可以列出 dp 转移方程。

+ $f_{n,n+1}=1$。
+ $f_{i,i+1}=\sum\limits_{k=j}^{n+1} [i\mid k]\sum\limits_{p=k+1}^{n+1} f_{j,p}$。

答案显然为 $\sum\limits_{i=2}^{n+1} f_{1,i}$。

此时可以写出 $O(n^3\log n)$ 的 dp 代码，得到 $42$ 分。

```cpp
    f[n][n + 1] = 1;
    for (int i = n - 1; i; --i)
        for (int j = i + 1; j <= n; ++j) {
            if (i + 1 == j)
                for (int x = i + 2; x <= n + 1; ++x)
                    f[i][j] = (f[i][j] + f[j][x]) % px;
            for (int k = j; k <= n + 1; ++k)
                if (k % i == 0)
                    for (int p = k + 1; p <= n + 1; ++p)
                        f[i][j] = (f[i][j] + f[j][p]) % px;
        }
    int s = 0;
    for (int i = 2; i <= n + 1; ++i)
        s = (s + f[1][i]) % px;
    printf("%lld\n", s);
```

然后发现里层枚举 $x$，$p$ 求的答案是形如求第一维为 $i$，第二维为一个 $f$ 数组后缀和的形式，因此动态开 $n$ 个后缀和维护答案。枚举 $k$ 可以直接 `for (int k = ((j + i - 1) / i) * i; k <= n + 1; k += i)`，于是就做完了。时间复杂度为 $O(n^2\log n)$。

还有就是这个题目氢微卡常，需要开 $O_2$，并且需要对取模做优化。比如说将值攒起来一起取模，或者说如果值 $v<2p$ 那么直接特殊判断求解。最后 `950ms` 惊险卡过。建议将时间限制放宽到 $3s$。

```cpp
long long f[5010][5010], g[5010][5010];
int n, pxx;
inline long long ga(long long v) {
    return v >= pxx ? v - pxx : v;
}
signed main() {
    scanf("%d%d", &n, &pxx);
    const int px = pxx;
    f[n][n + 1] = 1;
    for (int i = 1; i <= n + 1; ++i)
        g[n][i] = 1;
    for (int i = n - 1; i; --i) {
        for (int j = i + 1; j <= n; ++j) {
            if (i + 1 == j)
                f[i][j] = g[j][i + 2];
            for (int k = ((j + i - 1) / i) * i; k <= n + 1; k += i)
                f[i][j] += g[j][k + 1];
            f[i][j] %= px;
        }
        for (int j = n + 1; j; --j)
            g[i][j] = ga(g[i][j + 1] + f[i][j]);
    }
    long long s = 0;
    for (int i = 2; i <= n + 1; ++i)
        s = s + f[1][i];
    printf("%lld\n", s % px);
}
```
