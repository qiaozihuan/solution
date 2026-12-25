考虑阶梯化贡献，原式即为
$$
\sum_{x = 1}^{n} \sum_{i = 1}^{n - 1} [[p_i \leq x] \neq [p_{i + 1} \leq x]]
$$
枚举 $x$，记 $a_u = [u \leq x]$，设 $f_u$ 表示 $u$ 子树内的拓扑序数量，$g_{u, i}$ 表示 $u$ 子树内满足 $a_{p_i} = 1$ 的拓扑序 $\{p_i\}$ 数量，$h_{u, i}$ 表示 $u$ 子树内满足 $a_{p_i} \neq a_{p_{i + 1}}$ 的 $\{p_i\}$ 数量，转移即为
$$
h'_{u, i + j + 1} \gets {i + j \choose i}({siz_u - i + siz_v - j - 2 \choose siz_v - j} h_{u, i + 1}f_v + {siz_u - i + siz_v - j - 2 \choose siz_u - i} h_{v, j + 1}f_u + 2{siz_u - i + siz_v - j - 2 \choose siz_u - i - 1}(g_{u, i + 1}(f_v - g_{v, j + 1}) + g_{v, j + 1}(f_{u} - g_{u, i + 1})))\\
g'_{u, i + j + 1} \gets {i + j \choose i}({siz_u - i + siz_v - j - 1 \choose siz_v - j}g_{u, i + 1}f_v + {siz_u - i + siz_v - j - 1 \choose siz_u - i}g_{v, j + 1}f_u)\\
f'_{u} = f_u \times f_v \times {siz_u + siz_v \choose siz_u}\\
$$
注意 $u$ 一定是在 $u$ 子树的拓扑序最前面的，所以初始令 $siz_u = 0$，合并完所有儿子后再 $siz'_u \gets siz_u + 1$ 并将 $g_{u, i}$ 和 $h_{u, i}$ 对应移位。

时间复杂度为 $n$ 次树上背包，即 $\mathcal{O}(n^3)$。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 200 + 10, mod = 1e9 + 7;

struct{
    int v, nex;
} edge[maxn << 1];

int n, rt, res = 0;
int fac[maxn], ifac[maxn], siz[maxn], f[maxn], g[maxn][maxn], h[maxn][maxn], tmp[maxn];
int head[maxn], top = 0;

inline long long ksm(long long a, long long b){
    long long res = 1;
    for (;b; b & 1 && (res = res * a % mod), a = a * a % mod, b >>= 1);
    return res;
}

inline long long inv(long long x){
    return ksm(x, mod - 2);
}

inline long long c(int n, int m){
    return n >= m && m >= 0 ? (long long)fac[n] * ifac[m] % mod * ifac[n - m] % mod : 0;
}

template<typename Tp_x, typename Tp_y>
inline int mod_add(Tp_x x, Tp_y y){
    return x += y, x >= mod ? x -= mod : x;
}

template<typename Tp_x, typename Tp_y>
inline int self_mod_add(Tp_x &x, Tp_y y){
    return x = mod_add(x, y);
}

template<typename Tp, typename... Arg>
inline int mod_add(Tp x, Arg ...args){
    return x += mod_add(args...), x >= mod ? x -= mod : x;
}

inline void add(int u, int v, bool o = true){
    edge[++top].v = v, edge[top].nex = head[u], head[u] = top, o && (add(v, u, false), 1538);
}

inline void dfs(int u, int fa, int x){
    siz[u] = 0, f[u] = 1, mem(g[u], 0), mem(h[u], 0);
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v;
        if (v != fa){
            dfs(v, u, x);
            for (int i = 0; i <= siz[u]; i++){
                for (int j = 0; j <= siz[v]; j++){
                    self_mod_add(tmp[i + j + 1], c(i + j, i) * c(siz[u] - i - 2 + siz[v] - j, siz[v] - j) % mod * h[u][i + 1] % mod * f[v] % mod);
                    self_mod_add(tmp[i + j + 1], c(i + j, i) * c(siz[u] - i + siz[v] - j - 2, siz[u] - i) % mod * h[v][j + 1] % mod * f[u] % mod);
                    self_mod_add(tmp[i + j + 1], (c(i + j, i) * c(siz[u] - i + siz[v] - j - 2, siz[u] - i - 1) % mod * mod_add((long long)g[u][i + 1] * mod_add(f[v], mod - g[v][j + 1]) % mod, (long long)g[v][j + 1] * mod_add(f[u], mod - g[u][i + 1]) % mod) % mod << 1) % mod);
                }
            }
            for (int i = 0; i <= siz[u] + siz[v]; i++){
                h[u][i] = tmp[i], tmp[i] = 0;
            }
            for (int i = 0; i <= siz[u]; i++){
                for (int j = 0; j <= siz[v]; j++){
                    self_mod_add(tmp[i + j + 1], c(i + j, i) * mod_add(c(siz[u] - i - 1 + siz[v] - j, siz[v] - j) * g[u][i + 1] % mod * f[v] % mod, c(siz[u] - i + siz[v] - j - 1, siz[u] - i) * g[v][j + 1] % mod * f[u] % mod) % mod);
                }
            }
            f[u] = (long long)f[u] * f[v] % mod * c(siz[u] + siz[v], siz[v]) % mod, siz[u] += siz[v];
            for (int i = 0; i <= siz[u]; i++){
                g[u][i] = tmp[i], tmp[i] = 0;
            }
        }
    }
    siz[u]++;
    for (int i = siz[u]; i > 1; i--){
        g[u][i] = g[u][i - 1], h[u][i] = h[u][i - 1];
    }
    g[u][1] = u <= x ? f[u] : 0, h[u][1] = u <= x ? mod_add(f[u], mod - g[u][2]) : g[u][2];
}

int main(){
    scanf("%d %d", &n, &rt), fac[0] = 1;
    for (int i = 1; i <= n; i++){
        fac[i] = (long long)fac[i - 1] * i % mod;
    }
    ifac[n] = inv(fac[n]);
    for (int i = n - 1; ~i; i--){
        ifac[i] = (long long)ifac[i + 1] * (i + 1) % mod;
    }
    for (int i = 1; i < n; i++){
        int u, v;
        scanf("%d %d", &u, &v), add(u, v);
    }
    for (int i = 1; i <= n; i++){
        dfs(rt, 0, i);
        for (int j = 1; j <= n; j++){
            self_mod_add(res, h[rt][j]);
        }
    }
    printf("%d", res);

return 0;
}
```
