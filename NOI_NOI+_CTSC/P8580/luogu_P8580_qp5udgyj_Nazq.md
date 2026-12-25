### 定义状态
由于是环，且数据范围较小，考虑状压。

可以发现转移是和上一个人的罚球情况相关，可能会想到用 $0 / 1 / 2$ 来维护上一个人碰不到篮板、碰到没有进球、进球的情况（下述依次称为 $A, B, C$），但发现前两种状态对当前状态的影响是相同的，就合并前两个状态。
而且我们转移还要记录当前的人在环中的编号。
综上，定义 $f(S, i, 0 / 1)$，意为从 $S$ 状态一直罚球只剩一个人的期望次数，用 $0$ 表示上个人没进，$1$ 代表进了。

### 状态转移

转移，是根据当前的人的决策推到下一个状态。

当上一个人投中了，当前的人有三种情况，有 $A$ 和 $B$ 会下场，且本次罚球期望为 $1$。

$f(S, i, 1) = a_i f(S \setminus \{i\}, \mathrm{next}_i, 0) + b_i f(S \setminus \{i\}, \mathrm{next}_i, 0) + c_i f(S, \mathrm{next}_i, 1) + 1.$

当上一个人没投中，当前的人有三种情况，只有 $A$ 会下场，且本次罚球期望为 $1$。

$f(S, i, 0) = a_i f(S \setminus \{i\}, \mathrm{next}_i, 0) + b_i f(S, \mathrm{next}_i, 0) + c_i f(S, \mathrm{next}_i, 1) + 1.$

### 消除后效性

由于转移有后效性，考虑高斯消元。

先消第 $1$ 个转移方程，第 $2$ 个就只有 $2$ 个变量。而且以这种顺序解，可以使 $0 / 1$（上一个人的进球状态）相同的放在一堆消元。

但需要优化。高斯消元优化的思路之一是减少枚举量。

矩阵大概长这样
$$
\begin{pmatrix}

1 & x & 0 & 0 & y \\
0 & 1 & x & 0 & y \\
0 & 0 & 1 & x & y \\
x & 0 & 0 & 1 & y

\end{pmatrix}
$$
手模一下，我们把 $1 \sim 3$ 行依次与最后一行相减，
$$
\begin{pmatrix}

1 & x & 0 & 0 & y \\
0 & 1 & x & 0 & y \\
0 & 0 & 1 & x & y \\
x & 0 & 0 & 1 & y

\end{pmatrix}
\to
\begin{pmatrix}

1 & x & 0 & 0 & y \\
0 & 1 & x & 0 & y \\
0 & 0 & 1 & x & y \\
0 & x & 0 & 1 & y

\end{pmatrix}
\to
\begin{pmatrix}

1 & x & 0 & 0 & y \\
0 & 1 & x & 0 & y \\
0 & 0 & 1 & x & y \\
0 & 0 & x & 1 & y

\end{pmatrix}
\to
\begin{pmatrix}

1 & x & 0 & 0 & y \\
0 & 1 & x & 0 & y \\
0 & 0 & 1 & x & y \\
0 & 0 & 0 & x & y

\end{pmatrix}
$$
这样就会 $O(n)$ 得到行阶梯形矩阵。

### 特判 $-1$ 的情况

1. 存在 $2$ 个及以上的百发百中选手。
2. 没有人进球，但至少有两个百分百碰篮板的人。

### Warning
$i$ 下场后，$\mathrm{next}_i$ 在环内的相对位置可能会变。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int Mod = 1e6 + 33, N = 25;
ll inv[Mod], a[N], b[N], c[N], f[2][N][1 << 18], co[N][N];
int n, t, tot[1 << 18], _n, pos[1 << 18][N], c1, c2, c3, rk[1 << 18][N];
void Init(){
    inv[1] = 1;
    for(int i = 2; i < Mod; ++i)
        inv[i] = inv[Mod % i] * (Mod - Mod / i) % Mod;
    scanf("%d%d", &n, &t);
    for(int i = 1; i <= n; ++i){
        scanf("%lld%lld", &a[i], &b[i]);
        (a[i] *= inv[1000]) %= Mod;
        (b[i] *= inv[1000]) %= Mod;
        c[i] = ((1 - a[i] - b[i]) % Mod + Mod) % Mod;
        if(!a[i] && !b[i])++c1;
        if(!a[i] && !c[i])++c2;
        if(!c[i])++c3;
    }
    _n = 1 << n;
    for(int i = 1; i < _n; ++i)
        tot[i] = tot[i ^ i & -i] + 1;
    for(int state = 1, cnt = 0; state < _n; ++state){
        cnt = 0;
        for(int i = 0; i < n; ++i)
            if(state & 1 << i){
                pos[state][i] = ++cnt;
                rk[state][cnt] = i;
            }
    }
}
void Print(const int& cnt){
    for(int i = 1; i <= cnt; ++i, putchar(10))
        for(int j = 1; j <= cnt + 1; ++j)
            cout << co[i][j] << ' ';
    putchar(10);
}
void Gauss(const int& cnt){
    ll tf = 0;
//    Print(cnt);
    for(int colum = 1; colum < cnt; ++colum){
        tf = co[cnt][colum] * inv[co[colum][colum]] % Mod;
        co[cnt][colum] = (Mod + (co[cnt][colum] - tf * co[colum][colum]) % Mod) % Mod;
        co[cnt][colum + 1] = (Mod + (co[cnt][colum + 1] - tf * co[colum][colum + 1]) % Mod) % Mod;
        co[cnt][cnt + 1] = (Mod + (co[cnt][cnt + 1] - tf * co[colum][cnt + 1]) % Mod) % Mod;
    }
    for(int i = cnt; i; --i){
        for(int j = i + 1; j <= cnt; ++j)
            co[i][cnt + 1] = (Mod + (co[i][cnt + 1] - co[j][cnt + 1] * co[i][j] % Mod) % Mod) % Mod;
        (co[i][cnt + 1] *= inv[co[i][i]]) %= Mod;
    }
}
int main(){
    Init();
    if(c1 > 1 || c3 == n && c2 > 1)
        return puts("-1"), 0;
    for(int state = 1, posi; state < _n; ++state){
        if(tot[state] == 1)continue;
        memset(co, 0, sizeof(co));
        for(int i = 1, j = 0; i <= tot[state]; ++i){
            posi = rk[state][i];
            j = i == tot[state] ? 1 : i + 1;
            co[i][i] = 1;
            co[i][j] = (Mod - c[posi + 1] % Mod) % Mod;
            co[i][tot[state] + 1] = (a[posi + 1] * f[0][i == tot[state] ? j : j - 1][state ^ 1 << posi] % Mod + b[posi + 1] * f[0][i == tot[state] ? j : j - 1][state ^ 1 << posi] % Mod + 1) % Mod;
        }
        Gauss(tot[state]);
        for(int i = 1; i <= tot[state]; ++i)
            f[1][i][state] = co[i][tot[state] + 1];
        memset(co, 0, sizeof(co));
        for(int i = 1, j = 0; i <= tot[state]; ++i){
            posi = rk[state][i];
            j = i == tot[state] ? 1 : i + 1;
            co[i][i] = 1;
            co[i][j] = (Mod - b[posi + 1] % Mod) % Mod;
            co[i][tot[state] + 1] = (a[posi + 1] * f[0][i == tot[state] ? j : j - 1][state ^ 1 << posi] % Mod + c[posi + 1] * f[1][j][state] % Mod + 1) % Mod;
        }
        Gauss(tot[state]);
        for(int i = 1; i <= tot[state]; ++i)
            f[0][i][state] = co[i][tot[state] + 1];
    }
    printf("%lld\n", f[0][1][_n - 1]);
    return 0;
}
```
