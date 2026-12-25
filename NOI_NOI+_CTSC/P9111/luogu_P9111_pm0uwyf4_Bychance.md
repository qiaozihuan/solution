~~这题咋还能交题解。~~

浅做了一下这个题，挺好一题，常见 trick 吧算是。

首先肯定要刻画一下这个贡献，拆到每个点上，计算每个点的权值被计算到的次数，不难发现是这个点当前所在连通块大小。

口糊了一些部分分。

首先 $2^n$ 状物可以把当前删了那些点记到状态里然后枚举转移，复杂度 $n^2 2^n$，预计得分 $42$。

然后链也是平凡的，我们可以做一个区间 $dp$，意义是这段区间里的数还没被删，然后合并两段区间时记上中间那一点的贡献，复杂度 $n^3$，预计得分 $34$。

拼一起预计得分 $76$。

所以说部分分还是给的比较多的。

但是似乎对正解没什么启发作用。

考虑刻画这个连通块吧，发现其他题解里用了什么给边定向，挺好的说法，但似乎用不太到吧。

设 $f_{u, p, q}$ 表示以 $u$ 在其子树中所在连通块大小是 $p$，整棵树中所在连通块大小是 $q$ 的答案。

合并是考虑分类讨论 $u$ 先删还是 $son_u$ 先删即可，具体转移可参见以下代码。

```cpp
const int N = 4e2 + 7;
int n, a[N];
int sz[N];
int f[N][N][N], tmp[N][N];
vector<int> E[N];

inline void dfs(int x, int fa) {
    sz[x] = 1;
    rep(i, 1, n) f[x][i][1] = a[x];
    for (auto to : E[x]) if (to != fa) {
        dfs(to, x);
        rep(i, 1, n) rep(j, 1, n) tmp[i][j] = f[x][i][j], f[x][i][j] = -oo;
        rep(i, 1, n) rep(j, 1, sz[x]) rep(k, 1, sz[to]) {
            smax(f[x][i][j + k], tmp[i][j] + f[to][k][k] + k * a[x]);
            smax(f[x][i][j], tmp[i][j] + f[to][i + k][k]);
        }
        sz[x] += sz[to];
    }
    rep(i, 1, n) rep(j, 1, min(sz[x], i)) f[x][i][j] += a[x] * (i - j);
}

signed main() {
    std::ios::sync_with_stdio(false);   
    std::cin.tie(0);
    std::cout.tie(0);

    cin >> n;
    rep(i, 1, n) rep(j, 1, n) rep(k, 1, n) f[i][j][k] = -oo;
    rep(i, 1, n) cin >> a[i];
    rep(i, 2, n) {
        int x;
        cin >> x;
        E[x].eb(i);
        E[i].eb(x);
    }
    dfs(1, 1);
    int ans = -oo;
    rep(i, 1, n) smax(ans, f[1][i][i]);
    cout << ans << '\n';

    return 0;
}
```
