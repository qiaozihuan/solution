超级大神 @CatFromMars 推的题。

> 给出 $n\times m$ 的网格图，从 $(1,1)$ 走到 $(n,m)$ 再从 $(n,m)$ 走到 $(1,1)$，经过给出的 $k$ 个关键点，且两条路径不交，求方案数。
>
> $n,m\le 10^6,k\le 2000$。

注意到需要计数的回路相当于从 $(2,1)\to(n,m-1)$ 以及 $(1,2)\to(n-1,m)$ 只可向右向下走的两条不交链。

暂且不考虑相交情况，考虑可交情况下如何计数。将关键点按横坐标排序，设 $f_{i,j}$ 表示前 $\max(i,j)$ 个关键点都被覆盖，第一条链以 $i$ 结束，另一条链以 $j$ 结束的方案数。考虑第 $k=\max(i,j)+1$ 个关键点谁走，假设合法，有转移：

$$\begin{cases}f_{k,j}\gets f_{i,j}\times\dbinom{x_k-x_i+y_i-y_k}{x_k-x_i}\\f_{k,j}\gets f_{i,k}\times\dbinom{x_k-x_j+y_j-y_k}{x_k-x_i}\end{cases}$$

假设 $(n,m-1),(n-1,m)$ 分别为第 $A,B$ 个关键点，设上述答案为 $F(A,B)$。

考虑容斥，即尝试构造所有有交的路径数。由 LGV 引理可知，即交换终点后的结果，答案即为 $F(A,B)-F(B,A)$。下面构造双射来简要证明这个答案。

> 考虑一般情况，设第一条链为 $A_1\to B_1$，第二条链为 $A_2\to B_2$。考虑二者第一次相交点 $X$。交换二者相交后的路径，即 $A_1\to X\to B_1$ 变为 $A_1\to X\to B_2$，第二条链同理。由于二者均只能向下向右，无法回溯，故在确定走到 $X$ 后，彼此交换终点只是在乘法上交换。即 $A_1\to B_1,A_2\to B_2$ 与 $A_1\to B_2,A_2\to B_1$ 是存在双射关系的。

```cpp
int main (void) {

    int up = 2e6; fac[0] = 1;
    for (int i = 1; i <= up; i ++) fac[i] = fac[i - 1] * 1ll * i % P; ifac[up] = qpow (fac[up], P - 2);
    for (int i = up - 1; ~i; i --) ifac[i] = ifac[i + 1] * 1ll * (i + 1) % P; 

    scanf ("%d%d%d", &n, &m, &k);
    for (int i = 1; i <= k; i ++) {
        int u, v; scanf ("%d%d", &u, &v);
        if (u == 1 && v == 1 || u == n && v == m) { i --, k --; continue; }
        p.emplace_back (u, v);
    } p.emplace_back (1, 2); p.emplace_back (2, 1); p.emplace_back (n - 1, m), p.emplace_back (n, m - 1);
    sort (p.begin (), p.end ()); p.erase (unique (p.begin (), p.end ()), p.end ());  k = p.size () - 1;
    int a = 0, b = 0; 
    for (int i = 0; i <= k; i ++) if (p[i] == make_pair (1, 2)) a = i;
    for (int i = 0; i <= k; i ++) if (p[i] == make_pair (2, 1)) b = i;
    for (int i = 0; i <= k; i ++) if (p[i] == make_pair (n - 1, m)) A = i;
    for (int i = 0; i <= k; i ++) if (p[i] == make_pair (n, m - 1)) B = i;
    vector < vector <int> > f (k + 5, vector <int> (k + 5, 0));
    f[b - 1][b] = 1; // 不考虑 (1,..) 的点。
    for (int i = b - 1; i <= k; i ++)
        for (int j = b; j <= k; j ++) {
            int t = max (i, j) + 1;
            if (p[t].second >= p[i].second && p[t].first >= p[i].first) f[t][j] = (f[t][j] + f[i][j] * 1ll * comb (p[t].first - p[i].first + p[t].second - p[i].second, p[t].first - p[i].first)) % P;
            if (p[t].second >= p[j].second && p[t].first >= p[j].first) f[i][t] = (f[i][t] + f[i][j] * 1ll * comb (p[t].first - p[j].first + p[t].second - p[j].second, p[t].first - p[j].first)) % P;
        }   

    printf ("%d\n", (f[A][B] - f[B][A] + P) % P * 2 % P);

    return 0;
}
```
