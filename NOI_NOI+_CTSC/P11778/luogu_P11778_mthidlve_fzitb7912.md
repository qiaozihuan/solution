## 分析

如果一个黑色四联通块两两相对位置确定，那么这个连通块的形状就是唯一确定的。

不妨以左上角为基准求相对位置。对连通块维护哈希值，相对位置为 $(x,y)$ 的点定义其哈希值为 $A^xB^y$。连通块的哈希值为 $(\sum A^xB^y)\bmod p$。

每个连通块维护信息：基准点 $(x,y)$；哈希值 $H$。

对于原问题，到着做变成合并连通块。有两种情况：

1. 产生一个新的黑点 $(x_0,y_0)$。那么有 $x=x_0,y=y_0,H=A^0B^0$。
2. 合并两个连通块。不妨设基准点改变的那个连通块为 $(x_1,y_1,H_1)$；不变的为 $(x_2,y_2,H_2)$；合并后为 $(x,y,H)$。有：$x = x_2,y=y_2,H = H_2 + \frac{H_1 \cdot (A^{x_1}B^{y_1})}{A^{x_2}B^{y_2}}$。

具体维护可以直接用并查集，最后再用个 map 维护每种哈希值的连通块数量即可。

时间复杂度 $O(nm\log V+q)$。

## 代码

```cpp
#define id(x, y) (((x) - 1) * m + (y))

const int N = 1e3 + 10, M = 1e5 + 10, mod = 1e9 + 7;
int A = 12347, B = 79127;
int __1[N], __2[N];
int n, m, q;
int a[N][N], st[N][N];
int b[N * N], len;
int dx[] = {1, -1, 0, 0}, dy[] = {0, 0, 1, -1};
vector<pii> vec[N * N];
vector<int> Q[N * N];
int f[N * N];
struct node{ int x, y, H; } g[N * N];
map<int, int> mp;
ll ans;
ll res[M];

il void add(int v){
    ans -= 1ll * mp[v] * (mp[v] - 1) / 2;
    ++ mp[v];
    ans += 1ll * mp[v] * (mp[v] - 1) / 2;
    return ;
}
il void del(int v){
    ans -= 1ll * mp[v] * (mp[v] - 1) / 2;
    -- mp[v];
    ans += 1ll * mp[v] * (mp[v] - 1) / 2;
    return ;
}
il int G(int x, int y){
    return 1ll * __1[x] * __2[y] % mod;
}
il int find(int x){
    if(f[x] == x) return x;
    return f[x] = f[f[x]] = find(f[f[x]]);
}
il void merge(int u, int v){
    u = find(u), v = find(v);
    if(u == v) return ;
    auto [x1, y1, H1] = g[u];
    auto [x2, y2, H2] = g[v];
    if(x1 > x2 || (x1 == x2 && y1 > y2)){
        swap(x1, x2);
        swap(y1, y2);
        swap(H1, H2);
        swap(u, v);
    }
    del(H1), del(H2);
    int x = x1, y = y1, H = 1ll * (H1 + 1ll * H2 * G(x2, y2) % mod * qmi(G(x1, y1), mod - 2, mod) % mod) % mod;
    f[v] = u;
    g[u] = {x, y, H};
    add(H);
    return ;
}

il void solve(){
    {
        __1[0] = 1; UU(i, 1, N) __1[i] = 1ll * __1[i - 1] * A % mod;
        __2[0] = 1; UU(i, 1, N) __2[i] = 1ll * __2[i - 1] * B % mod;
    }
    n = rd, m = rd;
    U(i, 1, n) U(j, 1, m){
        a[i][j] = rd;
        b[++ len] = a[i][j];
        f[id(i, j)] = id(i, j);
        g[id(i, j)] = {i, j, 1};
    }
    sort(b + 1, b + len + 1), len = unique(b + 1, b + len + 1) - (b + 1);
    U(i, 1, n) U(j, 1, m){
        a[i][j] = lower_bound(b + 1, b + len + 1, a[i][j]) - b;
        vec[a[i][j]].emplace_back(i, j);
    }
    q = rd;
    U(i, 1, q){
        int t = upper_bound(b + 1, b + len + 1, rd) - b - 1;
        Q[t].emplace_back(i);
    }
    D(v, len, 1){
        for(auto id: Q[v]) res[id] = ans;
        for(auto [x, y]: vec[v]){
            add(1);
            st[x][y] = 1;
            UU(k, 0, 4){
                int x_ = x + dx[k];
                int y_ = y + dy[k];
                if(st[x_][y_]){
                    merge(id(x, y), id(x_, y_));
                }
            }
        }
    }
    U(i, 1, q) cout << res[i] << "\n";
	return ;
}
```
