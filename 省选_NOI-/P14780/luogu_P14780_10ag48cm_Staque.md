花了一个半小时做了这题。

红点为首都，黑点为普通城市。

首先对于子树符合要求的黑点对，可以直接跑树上背包，但问题是如果朴素换根的话就必须是 $O(n^3)$ 的，虽然可以多项式插值或者线段树分治手撕，但是前者我不会后者不好写，所以考虑改变状态或设定。

考虑对一个**合法**黑点集 $S$，如何求出其合法的红点方案数，这里我们需要分讨：

> 第一种情况是存在一个黑点，所有的黑点都在其子树内，称这个点为最高点 $u$，这时红点可以取在黑点连通块内，也就是 $siz_u-\sum_{v \neq u}^{v\in S} siz_v$。

> 第二种情况是不存在这个最高点，此时方案数为 $n-\sum_{v\in S} siz_v$。

因此第一种情况我们对这个最高点进行钦定，第二种情况对根节点分讨就做完了。

动态规划需要记录方案数和所有方案的 $\sum siz_v$，转移显然不必赘述。

对于最后统计答案，具体的，对于非根节点，当算完子树信息之后，我们钦定其父节点为最高点，然后计算其贡献，对于根节点一样做，只是统计答案的时候少一个最高点就是了。

时空复杂度 $O(n^2)$。

::::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define debug(...) fprintf(stderr, ##__VA_ARGS__)
using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned int;
bool MED;
using namespace std;
auto TST = std::chrono::high_resolution_clock::now();
//考虑钦定最高点 然后对没有祖先关系的点背包，这样应该是对的
//需要记录两个值 f_{u, i}->\sum siz g_{u, i}->solutions
const int N = 3005;
const int mod = 1e9 + 7;
template<typename T, typename U> inline void add(T &x, const U &y) {
    x = (x + y + mod) % mod;
}
u64 f[N][N], g[N][N], tmp1[N], tmp2[N];
int n, siz[N], ans[N];
vector<int> G[N];
void dfs(int u, int fa) {
    siz[u] = 0, f[u][0] = 1;
    for(auto v : G[u]) {
        if(v == fa) continue;
        dfs(v, u);
        for(int i = 0; i <= siz[u] + siz[v]; i++) tmp1[i] = tmp2[i] = 0;
        for(int i = 0; i <= siz[u]; i++)
            for(int j = 0; j <= siz[v]; j++) {
                add(tmp2[i + j], (f[u][i] * g[v][j]) % mod + (f[v][j] * g[u][i]) % mod);
                add(tmp1[i + j], f[u][i] * f[v][j] % mod);
            }
        siz[u] += siz[v];
        for(int i = 0; i <= siz[u]; i++) f[u][i] = tmp1[i], g[u][i] = tmp2[i];
    }
    siz[u]++;
    // for(int i = 1; i <= siz[u]; i++) debug("%lld %lld %d %d:: \n", f[u][i], g[u][i], u, i);
    for(int i = 1; i <= siz[u]; i++) add(ans[i + 1 + (u != 1)], (f[u][i] * siz[u]) % mod - g[u][i]);
    f[u][1] = (f[u][1] + 1) % mod, g[u][1] = (g[u][1] + siz[u]) % mod;
}
void test_solve() {
    cin >> n;
    for(int i = 1, x, y; i < n; i++)
        cin >> x >> y, G[x].push_back(y), G[y].push_back(x);
    dfs(1, 0);
    ans[1] = n, ans[2] = n * (n - 1);
    for(int i = 1; i <= n; i++) cout << ans[i] << ' ';
}
bool MST;
int main() {
    cin.tie(0)->sync_with_stdio(0);
    debug("%.3f MB\n", -(&MST - &MED) / 1048576.0);
    int TC = 1; while(TC--) test_solve();
    auto TED = std::chrono::high_resolution_clock::now();
    cerr << std::chrono::duration_cast<std::chrono::milliseconds>(TED - TST).count() << "ms\n";
    return 0;
}
```
::::
