显然考虑记录 $u$ 子树内最长的没有相同颜色的到 $u$ 的链的长度，但是转移时如果这条链的某个颜色在 $u\to fa_u$ 这条边出现，会需要知道次长链的长度，所以就再记一个最长的满足与最长链没有公共颜色的链的长度。

设 $f_{u,i,j}$ 表示 $u$ 子树内的最长链长度 $\le i$，与最长链没有公共颜色的最长链长度 $\le j$ 时，最多能使用的不同颜色数量。

设 $u$ 的最长链是从子树 $v_0$ 延伸上来的。对某一个儿子 $v$，$v\to u$ 的边的颜色只有以下 $3$ 种可能：

1. 一个新颜色。

2. $v$ 的最长链上的某个颜色。

3. $v_0\to u$ 的颜色。

合并可以把所有子树拿出来 DP。为了方便转移，把所有 DP 状态的长度维的定义都改为“不超过”。

注意到，如果两条从 $u$ 出发的链没有公共颜色，那么它们的长度之和必须小于 $k$。因此，只需要考虑 $i+j<k$ 的状态。

又因为 $j\le i$，所以 $2j<k$，即两条长度均不超过 $j$ 的链拼接后一定合法。因此，只需要考虑至多一个子树贡献长度超过 $j$ 的链。

设 $g_{i,j,0/1}$ 表示最长链长度 $\le i$，次长链长度 $\le j$，是否已经确定了贡献较长链的子树。

转移：

- $g_{i,j,0/1}\gets g_{i,j,0/1}+f_{v,i-1,i-1}$

- $g_{i,j,0/1}\gets g_{i,j,0/1}+f_{v,k-1,j-1}$

- $g_{i,j,0/1}\gets g_{i,j,0/1}+f_{v,j-1,j-1}+1$

- $g_{i,j,1}\gets g_{i,j,0}+f_{v,i-1,i-1}+1$

- $g_{i,j,1}\gets g_{i,j,0}+f_{v,k-1,i-1}$

前三种转移将 $v$ 作为普通子树，后两种转移将 $v$ 作为贡献较长链的子树。

其中，第一、二、五种转移复用已有颜色，第三、四种转移使用一个新颜色，因此答案增加 $1$。

合并完所有子树后，令 $f_{u,i,j}=g_{i,j,1}$，再进行二维前缀最大值转移。

最终答案为 $f_{1,k-1,k-1}$。

时间复杂度 $O(nk^2)$，空间复杂度 $O(nk^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

const int N = 1e5 + 5;
vector<int> p[N];
int f[N][32][32];
int g[32][32][2], n, m, h[32][32][2];
void chkmax(int &x, int y) {
    if(x < y) x = y;
}
void dfs(int u, int fa) {
    for(int v : p[u]) if(v != fa) dfs(v, u);
    memset(g, 0, sizeof(g));
    for(int v : p[u]) if(v != fa) {
        memset(h, 0, sizeof(h));
        for(int i = 0; i < m; i++) {
            for(int j = 0; j <= i; j++) {
                if(i) chkmax(h[i][j][0], g[i][j][0] + f[v][i - 1][i - 1]);
                if(i) chkmax(h[i][j][1], g[i][j][1] + f[v][i - 1][i - 1]);
                if(j) chkmax(h[i][j][0], g[i][j][0] + f[v][m - 1][j - 1]);
                if(j) chkmax(h[i][j][1], g[i][j][1] + f[v][m - 1][j - 1]);
                if(i) chkmax(h[i][j][1], g[i][j][0] + f[v][m - 1][i - 1]);
                if(j) chkmax(h[i][j][0], g[i][j][0] + f[v][j - 1][j - 1] + 1);
                if(j) chkmax(h[i][j][1], g[i][j][1] + f[v][j - 1][j - 1] + 1);
                if(i) chkmax(h[i][j][1], g[i][j][0] + f[v][i - 1][i - 1] + 1);
            }
        }
        memcpy(g, h, sizeof(g));
    }
    for(int i = 0; i < m; i++)
        for(int j = 0; i + j < m; j++)
            f[u][i][j] = g[i][j][1];
    for(int i = 0; i < m; i++)
        for(int j = 0; j <= i; j++) {
            if(i) f[u][i][j] = max(f[u][i][j], f[u][i - 1][j]);
            if(j) f[u][i][j] = max(f[u][i][j], f[u][i][j - 1]);
        }
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    cin >> n >> m;
    for(int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        p[u].push_back(v);
        p[v].push_back(u);
    }
    dfs(1, 0);
    cout << f[1][m - 1][m - 1] << '\n';
}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
