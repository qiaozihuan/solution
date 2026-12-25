## 分析

不难发现，回路一定是凸多边形。

每个三角形与跟它边相邻的三角形连边，得到树。那么合法的凸多边形一定唯一对应树上一个连通块。

问题变成对树上连通块计数。

时间复杂度 $O(n\log n)$。



## 代码

```cpp
const int N = 1e6 + 10, mod = 1e9 + 7;
int n;
pii E[N];
vector<int> vec[N];
map<int, int> mp;
int idx;
vector<int> e[N];
int f[N], res;

il int Hs(int x, int y, int z){
    if(x > y) swap(x, y);
    if(y > z) swap(y, z);
    if(x > y) swap(x, y);
    return x * (n + 2) * (n + 2) + y * (n + 2) + z;
}
il int Id(int x, int y, int z){
    int H = Hs(x, y, z);
    if(!mp.count(H)) mp[H] = ++idx;
    return mp[H];
}
il void dfs(int u, int fa){
    f[u] = 1;
    for(auto v: e[u]) if(v != fa){
        dfs(v, u);
        f[u] = f[u] * (f[v] + 1) % mod;
    }
    res = (res + f[u]) % mod;
    return ;
}

il void solve(){ 
    n = rd;
    U(i, 1, n){
        if(i + 1 <= n) vec[i].emplace_back(i + 1);
        else vec[i].emplace_back(1);
        if(i - 1 >= 1) vec[i].emplace_back(i - 1);
        else vec[i].emplace_back(n);
    }
    U(i, 1, n - 3){
        E[i] = {rd, rd};
        if(E[i].x > E[i].y) swap(E[i].x, E[i].y);
        vec[E[i].x].emplace_back(E[i].y);
        vec[E[i].y].emplace_back(E[i].x);
    }
    U(i, 1, n) sort(vec[i].begin(), vec[i].end());
    U(i, 1, n - 3){
        auto [x, y] = E[i];
        int z1, z2;
        z1 = lower_bound(vec[x].begin(), vec[x].end(), y) - vec[x].begin() - 1; z1 = vec[x][z1];
        z2 = upper_bound(vec[x].begin(), vec[x].end(), y) - vec[x].begin();
        if(z2 == vec[x].size()) z2 = vec[x].front();
        else z2 = vec[x][z2];
        int u = Id(x, y, z1);
        int v = Id(x, y, z2);
        e[u].emplace_back(v);
        e[v].emplace_back(u);
    }
    dfs(1, 0);
    cout << res;
	return ;
}
```
