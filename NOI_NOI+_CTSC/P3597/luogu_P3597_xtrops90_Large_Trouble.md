## 关于题目

[题目传送门](https://www.luogu.com.cn/problem/P3597)

### 题目大意

给定一个边权为 $1 \sim 3$ 的有向带权图，求其第 $k$ 短路的长度。

## 解题思路

看到 $k \le 10^{18}$，可以肯定需要实现一个带 $\log$ 的路径计数算法。这里使用倍增 Floyed。

考虑到逐个求 $k$ 时边权有些麻烦，我们可以将点 $i$ 拆成三个点：$i_0, i_1, i_2$。其中 $i_j$ 表示还有 $j$ 步就能到 $i$ 的点。当连接 $i, j$ 这条边的时候，可直接将 $i_0, j_{w-1}$（假设 $w$ 为边权）连边。

（注意，在此定义下，$i_0 = j_w$，而没有 $i_{-1}$，因此需要这样连边。另外，为了防止在 Floyed 过程中错误地统计 $i_w(w \not= 0)$ 到其它点的路径数，我们在后面只应把 $i_0$ 与 $n+1$ 连边）

建图之后，我们令 $f_{i, j, o}$ 表示从 $i$ 到 $j$ 长度 $\le 2^o$ 的路径个数。可以推出转移式：

$$f_{i, j, o} = \sum_{l=1}^n f_{i, l, o-1} \times f_{l, j, o-1}$$

等等，这只能算出恰好长度为 $2^o$ 路径的个数。而如何计算 $\le 2^o$ 的路径个数呢？我们考虑同样把路径二进制拆分，在计算第 $o$ 阶段的时候计算长度 $\le 2^o$ 但 $> 2^{o-1}$ 的路径个数，更新到 $f_{i, j, o}$ 中。

详细地，对于 $\le 2^{o-1}$ 的路径，我们新增一个点 $n+1$，并对其设置自环，再令其连接所有 $i_0$。这样一定满足 $f_{o-1, i_0, n+1} \not=0$。这个数值由于自环可以源源不断地加边，于是不断与更大的 $f_{o, i, j}$ 结合，诞生出了所有 $\le 2^o$ 的路径。而且我们通过这样的方案，把 $\le 2^{o-1}$ 的路径从 $f_{o-1, i, j}$ 之和转移到了 $f_{o,i,n}$。这样就完成了计算。

接下来，把 $f$ 融合为总路径数 $< k$ 的矩阵 $g$ 即可。注意，统计“总路径数”也只能统计 $f_{i_0, j_0}$ 或 $f_{i_0, n + 1}$。题目给出的数据中，亲测路径的长度 $< 2^{64}$，因此只需要枚举 $o$ 为 $0 \sim 63$ 即可。不过，为了防止溢出，需要当总路径数 $\ge k$ 时立即停止 $o$ 的增加，求出上限 $p$，在这个范围内求答案即可。

该做法极其精妙，请结合代码理解。

## 正确代码

::::success[Code]{open}
```cpp
# include <cstdio>
# include <cstring>

long long n, m, k, p, u, v, w, ans;
long double sum, f[70][200][200], g[200][200], h[200][200];

long long id(long long u, long long v) {
    return (u - 1) * 3 + v + 1; }

void add(long long u, long long v) { f[0][u][v] ++; }

int main( ) {

    scanf("%lld %lld %lld", &n, &m, &k);

    for(long long i = 1; i <= n; i++) {
        add(id(i, 2), id(i, 1));
        add(id(i, 1), id(i, 0));
    }

    for(long long i = 1; i <= m; i++) {
        scanf("%lld %lld %lld", &u, &v, &w);
        add(id(u, 0), id(v, w - 1));
    }   n = n * 3;

    ++ n;
    for(long long i = 1; i < n; i++)
        if(i % 3 == 1)
            add(i, n);
    f[0][n][n] = 1ll;

    for(long long o = 1; o <= 63; o++) {
        if(o > 62)  return printf("-1\n"), 0;
        for(long long l = 1; l <= n; l++)
            for(long long i = 1; i <= n; i++)
                for(long long j = 1; j <= n; j++)
                    f[o][i][j] += f[o - 1][i][l] * f[o - 1][l][j];
        p = o, sum = 0;
        for(long long i = 1; i < n; i++)
            if(i % 3 == 1)    sum += f[o][i][n] - 1;
        for(long long i = 1; i < n; i++)
            for(long long j = 1; j < n; j++)
                if(i % 3 == 1 && j % 3 == 1)
                    sum += f[o][i][j];
        if(sum >= k)    break;
    }

    memset(h, 0, sizeof(h));
    for(long long i = 1; i <= n; i++)
        h[i][i] = 1ll;

    for(long long o = p; o >= 0; o--) {
        memset(g, 0, sizeof(g));    sum = 0;
        for(long long l = 1; l <= n; l++)
            for(long long i = 1; i <= n; i++)
                for(long long j = 1; j <= n; j++)
                    g[i][j] += h[i][l] * f[o][l][j];
        for(long long i = 1; i < n; i++)
            if(i % 3 == 1)    sum += g[i][n] - 1;
        for(long long i = 1; i < n; i++)
            for(long long j = 1; j < n; j++)
                if(i % 3 == 1 && j % 3 == 1)
                    sum += g[i][j];
        if(sum >= k)    continue;
        else   ans += (1ll << o);
        for(long long i = 1; i <= n; i++)
            for(long long j = 1; j <= n; j++)
                h[i][j] = g[i][j];
    }

    printf("%lld\n", ans + 1);

    return 0;

}
```
::::


## 结语

这道题其实不难，仅仅考察普通的套路。（当然，拆点、倍增 Floyed 等套路也并非独立思考想不出来，我也独立想出过拆点这一套路。）但是深刻的理解每一步及其本质，则是在这种细节较多的题里面比较重要的。

代码竟然跑进了第一页最优解！（惊）

**The End.**
