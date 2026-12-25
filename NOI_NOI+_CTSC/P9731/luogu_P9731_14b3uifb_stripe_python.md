> 给定一个 $m \times k$ 的矩阵，值域为 $[1,n]$。你需要将每行重排，使得 $\forall i \in [1,n]$，数字 $i$ 在所有列中出现次数的极差不超过 $1$。输出构造。**保证 $\mathbf{k}$ 是 $\mathbf{2}$ 的幂。**
>
> $n,m,k \le 10^5$，$m\times k \le 5 \times 10^5$，2 秒，1024 MB。

考虑 $k=2$。对于同行的两个数 $u_i,v_i$，只要考虑重排为 $[u_i,v_i]$ 还是 $[v_i,u_i]$。

建图 $u_i \leftrightarrow v_i$ 并用边的方向表示决策。则题目的约束转化为每个点的出入度之差 $\le 1$。套路地建超级源点对所有奇度数点连边，跑出一条欧拉回路表示决策即可。可以获得 [35pts](https://www.luogu.com.cn/record/289543271)。

将其推广到一般情形。对列分治，设当前区间为 $[l,r]$，分治中心为 $m$。我们用上面的算法将数划分到 $[l,m]$ 和 $(m,r]$ 进行归纳构造。

具体地，考虑连边 $a_{i,j} \leftrightarrow a_{i,j+m-l+1}$，其中 $i \in [1,m], j \in [l,m]$。则边的两个端点必然被划分到两侧，用边的方向表示决策。建超级源点向所有奇度数点连边，跑欧拉回路得到方案后递归。正确性考虑 $c \to \lfloor c/2 \rfloor$ 和 $c \to \lceil c/2 \rceil$ 时不存在 $\ge 2$ 的层。

复杂度 $O(mk \log k)$。

```cpp line-numbers
const int N = 2e5 + 5;
int n, m, k;
vector<int> a[N];
vector<tuple<int, int, int>> e[N];
int hd[N], vis[40*N];
void dfs(int u, vector<int>& ans) {
    for (int& i = hd[u]; i < (int)e[u].size(); ) {
        auto [v, id, d] = e[u][i++];
        if (vis[id]) continue;
        vis[id] = true, dfs(v, ans); 
        if (id < (int)ans.size()) ans[id] = d;
    }
}

void solve(int l, int r) {
    if (l == r) return;
    int mid = (l + r) >> 1, ln = mid - l + 1, cnt = 0;
    vector<tuple<int, int, int>> vec;
    vector<int> cur;
    for (int i = 1; i <= m; i++) 
        for (int j = l; j <= mid; j++) {
            int u = a[i][j], v = a[i][j + ln];
            e[u].emplace_back(v, cnt, 0), e[v].emplace_back(u, cnt, 1);
            cur.emplace_back(u), cur.emplace_back(v);
            vec.emplace_back(i, j, j + ln), cnt++;
        }
    vector<int> ans(cnt, -1);
    sort(cur.begin(), cur.end()), cur.erase(unique(cur.begin(), cur.end()), cur.end());
    for (int u : cur) if (e[u].size() & 1)
        e[0].emplace_back(u, cnt, -1), e[u].emplace_back(0, cnt, -1), cnt++;
    cur.emplace_back(0);
    for (int u : cur) dfs(u, ans);
    for (int i = 0; i < (int)ans.size(); i++) {
        auto [u, x, y] = vec[i];
        if (ans[i]) swap(a[u][x], a[u][y]);
    }
    for (int u : cur) e[u].clear(), hd[u] = 0;
    fill(vis, vis + cnt, 0);
    solve(l, mid), solve(mid + 1, r);
}

void _main() {
    cin >> m >> k >> n;
    for (int i = 1; i <= m; i++) {
        a[i].resize(k);
        for (int j = 0; j < k; j++) cin >> a[i][j];
    }
    solve(0, k - 1);
    for (int i = 1; i <= m; i++) 
        for (int j = 0; j < k; j++) cout << a[i][j] << " \n"[j == k-1];
}
```
