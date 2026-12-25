由于 $f(s)$ 的拆分方式不关心顺序，故有 $f(i)=\sum_{j\in [i-m,i)} f(j)$（$f(0)=1$），可理解为在 $f(j)$ 的拆分基础上，添加一个大小为 $(i-j)$ 的数。

那么构造矩阵 $F_i=\begin{bmatrix}f(i) & f(i-1) & f(i-2) & \cdots & f(i-m+1)\end{bmatrix}$，矩阵快速幂转移即可求出 $f(i)=F_i(1,1)$，假设转移矩阵为 $A$，那么有 $F_i=F_0\times A^{i}$。

由初中数学知识，$F_{x+y}+F_{z+w}=F_0\times(A^x\times A^y+A^z\times A^w)$，故 $g(s)$ 就相当于将字符串 $s$ 拆成若干段，每一段的转移矩阵相乘，不同拆法的转移矩阵相加。设 $G_i$ 表示 $s$ 前 $i$ 位的转移矩阵，则有转移 $G_i=\sum_{j\in [1,i]}G_{j-1}\times A^{s[j:i]}$。

但是 $|s|\le 500$，$A^{s[j:i]}$ 将会涉及指数高精。考虑递推求出所有的 $A^{s[j:i]}$，可以将 $s[j:i]$ 拆位，先求出每个数码的转移矩阵。设 $B_{i,j}=A^{i\times 10^j}$，递推可求。接着设 $C_{j,i}$ 表示 $s[j:i]$ 的转移矩阵，则有 $C_{j,i}=C_{j+1,i}\times B_{s_j,i-j}$。

最终答案即为 $(F_0\times G_{|s|})(1,1)$。

忽略矩阵乘法，求 $B$ 时间 $O(10\times |s|)$，求 $C$ 时间 $O(|s|^2)$，求 $G$ 时间 $O(|s|^2)$。瓶颈在求 $C,G$，时间复杂度为 $O(m^3|s|^2)$，可以通过。

核心代码：

```cpp
cin >> s >> m;
n = s.size(), s = " " + s;
matrix a(m, m, 0);
for (int i = 1; i <= m; i++) {
    a.d[i][1] = 1;
    if (i < m)
        a.d[i][i + 1] = 1;
}
matrix b[10][N];
for (int i = 0; i < 10; i++) {
    b[i][0] = pow_matrix(a, i);
    for (int j = 1; j <= n; j++)
        b[i][j] = pow_matrix(b[i][j - 1], 10);
}
matrix c[N][N];
for (int i = n; i; i--) {
    c[i][i] = b[s[i] - 48][0];
    for (int j = i - 1; j; j--)
        c[j][i] = c[j + 1][i] * b[s[j] - 48][i - j];
}
matrix g[N];
g[0] = matrix(m, m, 0);
g[0].d[1][1] = 1; // 直接令 G0 = F0
for (int i = 1; i <= n; i++) {
    g[i] = matrix(m, m, 0);
    for (int j = 1; j <= i; j++)
        g[i] = g[i] + g[j - 1] * c[j][i];
}
cout << g[n].d[1][1];
```
