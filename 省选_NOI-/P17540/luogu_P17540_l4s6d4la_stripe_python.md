> 称区间 $[l,r]$ 是合法的，当且仅当 $l \ne 1$ 且 $\forall i \in [0,r-l], a_{i+1}=a_{i+l}$。
>
> 定义序列的权值为最长合法区间 $[l,r] \subseteq [1,n]$ 的长度，不存在为 $0$。
>
> 给定长为 $n$ 的序列 $a_i$，求 $a_i$ 的所有本质不同重排中，权值最小的重排数。
>
> 多测，$T \le 5$，$n \le 10^7$，2.5 秒，512 MB。

**性质** 最小权值必为 $0,1,n-1$ 三者之一。

- 若 $a_i$ 全相等，权值必为 $n-1$，方案数 $1$。

- 若存在某个 $a_i$ 仅出现 $1$ 次，将其放在开头，权值为 $0$，方案数
  $$
  \sum \limits_{i \ge 1} [c_i=1] \dfrac{(n-1)!}{\prod \limits_{j \ne i} c_j!}
  $$

- 若所有元素均出现 $\ge 2$ 次，取任意颜色 $x$，构造形如 $[x,\cdots,x \sim x]$ 的序列，权值即为 $1$。

下面对权值为 $1$ 的情形计数。枚举 $a_1=x,a_2=y$ 分讨：

- 若 $x=y$，剩余 $c_x-2$ 个颜色 $x$ 必须隔开，选法 $\dbinom{n-c_x}{c_x-2}$。合并非 $x$ 颜色任意排列的方案数得
  $$
  \sum_{x \ge 1}\dfrac{(n-c_x)!}{\prod \limits_{i \ne x} c_i!} \binom{n-c_x}{c_x-2}
  $$

- 若 $x \ne y$，序列不应出现 $xy$ 子串。考虑容斥，钦定至少 $k$ 个 $xy$ 子串，容斥系数 $(-1)^k$。

  - 需要填入 $3 \sim n$ 位置，有 $n-2-2k$ 个自由位置。
  - 剩余 $c_x-k-1$ 个 $x$，$c_y-k-1$ 个 $y$ 无限制。贡献是多重集排列数。
  - 由捆绑法得钦定方案数 $\dbinom{n-2-k}{k}$。

  综上可列得这种情形的答案式
  $$
  \sum_{x\ge 1} \sum_{y \ge 1}[x \ne y]\sum_{k \ge 0} (-1)^k \binom{n-k-2}{k} \dfrac{(n-2-2k)!}{(c_x-k-1)!(c_y-k-1)!\prod\limits_{i \ne x, y} c_i!}
  $$

令 $f(n,k)=\dfrac{n!}{(n-k-1)!}$，我们有
$$
\dfrac{1}{(c_x-k-1)!(c_y-k-1)!\prod\limits_{i \ne x, y} c_i!}=f(c_x,k) \times f(c_y,k) \times  \prod_{i \ge 1}\dfrac{1}{c_i!}
$$
常数 $ \prod\limits_{i \ge 1}\dfrac{1}{c_i!}$ 提到前面。利用恒等式 $\sum \limits_{x \ne y} f_xf_y=\left(\sum f_x\right)^2-\sum f^2_x$，设
$$
\begin{aligned}
F_k&=\sum_{i=1}^n f(c_i,k)\\
G_k&=\sum_{i=1}^n f^2(c_i,k)
\end{aligned}
$$
从而 $\sum \limits_{x \ne y} f(c_x,k) \times f(c_y,k)=F_k^2-G_k$。交换求和顺序，外层枚举 $k$ 列出
$$
\left(\prod\limits_{i \ge 1}\dfrac{1}{c_i!}\right)\sum_{k \ge 0} (-1)^k \binom{n-k-2}{k} (n-2-2k)! (F_k^2-G_k)
$$
注意 $f(n,k)$ 在 $k \ge n$ 时为 $0$，故 $k \le c_x-1$，可以用 $\sum c_x$ 的复杂度计算所有 $f$，再贡献到 $F,G$ 上。

单测总复杂度 $O(n)$。

```cpp line-numbers
const int N = 1e7 + 5, M = 2e5 + 5;
comb<mint, N+5> C(N);
int n, m, c[M];
mint f[N], g[N];

void _main() {
    cin >> m; n = 0;
    for (int i = 1; i <= m; i++) cin >> c[i], n += c[i];
    if (m == 1) return cout << 1 << '\n', void();
    sort(c + 1, c + m + 1);
    if (c[1] == 1) {
        mint res = 0, q = 1;
        for (int i = 1; i <= m; i++) q *= C.ifac[c[i]];
        for (int i = 1; i <= m; i++) if (c[i] <= 1) res += q;
        cout << res * C.fac[n-1] << '\n'; return;
    }
    mint res = 0, q = 1;
    for (int i = 1; i <= m; i++) q *= C.ifac[c[i]];
    for (int x = 1; x <= m; x++) 
        res += q * C.fac[c[x]] * C.fac[n-c[x]] * C(n-c[x], c[x]-2);
    fill(f, f + n + 1, 0), fill(g, g + n + 1, 0);
    for (int i = 1; i <= m; i++) 
        for (int k = 0; k < c[i]; k++) {
            mint w = C.fac[c[i]] * C.ifac[c[i]-k-1];
            f[k] += w, g[k] += w * w;
        }
    mint cur = 0;
    for (int k = 0; 2*k <= n-2; k++) {
        mint v = C(n-k-2, k) * C.fac[n-2-2*k] * (f[k]*f[k] - g[k]);
        if (k & 1) cur -= v;
        else cur += v;
    }
    res += cur * q;
    cout << res << '\n';
}
```
