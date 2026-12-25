> 给定长为 $n$ 的序列 $a_i$。对满足下列条件的有标号无根树计数：
>
> - 设 $S$ 为度数最大的节点集合。满足度数为 $1$ 的节点数目 $\ge \max \limits_{i \in S} a_i$。
>
> 多测，$\sum n \le 250$，7 秒，512 MB。

由 Prüfer 序列双射到 $p_1\sim p_{n-2}$。熟知 $u$ 的出现次数 $=\text{deg}_u-1$，问题转化为，对满足下列条件的 $p_i$ 序列计数：

- $\forall i\in [1,n-2], p_i \in [1,n]$。
- 设 $S$ 为众数集合，$T=\{p_1,p_2,\cdots,p_{n-2}\}$，满足 $n-|T| \ge \max \limits_{i\in S} a_i$。

将 $a_i$ 升序排序，枚举 $|S|=x$，众数出现次数 $y$，$z=\max S$，以及 $c=|T|$。要求 $n-c \ge a_z \land xy\le n-2$，复杂度是调和型枚举 $O(n^3 \log n)$。

- 从 $<z$ 的数中选定 $x-1$ 个得到 $S\setminus \{z\}$，方案数 $\dbinom{z-1}{x-1}$。
- 从剩余 $n-x$ 个数里选 $c-x$ 个得到 $T \setminus S$，方案数 $\dbinom{n-x}{c-x}$。
- 确定众数 $S$ 的位置，方案数 $\dbinom{n-2}{xy} \dfrac{(xy)!}{(y!)^x}$。
- 确定 $T \setminus S$ 的位置，所有数必须出现 $1\sim y-1$ 次。空位数 $m=n-2-xy$。
  - 枚举 $c-x$ 个数的出现次数 $r_1 \sim r_{c-x}$，要求 $r_i \in [1,y)$ 且 $\sum r=m$，系数 $\dbinom{m}{r_1,r_2,\cdots,r_{c-x}}$。
  - 直接 EGF 刻画，方案数 $m![x^m] \left(\sum\limits_{i=1}^{y-1} \dfrac{x^i}{i!}\right)^{c-x}$。取固定的 $y$ 截断到 $x^{n-y}$，NTT 可以 $O(n^3 \log n)$ 预处理。

代码使用暴力卷积做 $O(n^4)$，跑的飞快。

```cpp
const int N = 255;
comb<mint, N+5> C(N);
int n, a[N];

mint f[N][N][N], p[N], q[N];
void prework() {
    for (int y = 1; y <= 250; y++) {
        const int n = 250 - y;
        fill(q, q + n, 0);
        for (int i = 1; i < y; i++) q[i] = C.ifac[i];
        fill(p, p + n, 0), p[0] = 1;
        for (int k = 0; k <= 250; k++) {
            copy(p, p + n, f[y][k]), fill(p, p + n, 0);
            for (int i = 0; i < n; i++)
                for (int j = 1; i+j < n; j++)
                    p[i+j] += f[y][k][i] * q[j];
        }
    }
}

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    sort(a + 1, a + n + 1);
    mint res = 0;
    for (int x = 1; x <= n-2; x++)
        for (int y = 1; x * y <= n-2; y++) 
        for (int z = x; z <= n; z++) {
            int m = n - 2 - x*y;
            mint u = C(z-1, x-1) * C.fac[m]
                * C.fac[x*y] * C.ifac[y].pow(x) * C(n-2, x*y);
            for (int c = x; c <= x+m && n-c >= a[z]; c++) 
                res += u * f[y][c-x][m] * C(n-x, c-x);
        }
    cout << res << '\n';
}
```
