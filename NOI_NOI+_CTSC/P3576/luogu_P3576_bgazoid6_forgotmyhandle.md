[题目传送门](https://www.luogu.com.cn/problem/P3576)

## 分析
首先根据下取整除法的性质：$\lfloor \frac{\lfloor \frac{a}{x} \rfloor}{y} \rfloor = \lfloor \frac{a}{xy} \rfloor$。所以只需要对每个点求出结束时乘的所有东西的乘积即可。从关键边的两个端点开始 dfs，dfs 的过程中求出到每个点的乘积，然后对于每个点，设这个乘积为 $a$，则如果从这个点以 $[ak, a(k + 1) - 1]$ 之间的数量出发，就会到关键边被吃掉。所以可以直接二分，然后就可以直接求出有多少群从这个点出发的蚂蚁会被吃到。

## 代码
```cpp
#include <iostream>
#include <algorithm>
#define int long long
using namespace std;
const int lim = 1000000621;
int n, g, k;
int head[1000005], nxt[2000005], to[2000005], ecnt;
void add(int u, int v) { to[++ecnt] = v, nxt[ecnt] = head[u], head[u] = ecnt; }
int p, q;
int a[1000005];
int deg[1000005];
int mul[1000005][2], dist[1000005][2];
void dfs(int x, int fa, int s) {
    for (int i = head[x]; i; i = nxt[i]) {
        int v = to[i];
        if (v != fa) {
            mul[v][s] = min(lim, mul[x][s] * (deg[x] - 1));
            dist[v][s] = dist[x][s] + 1;
            dfs(v, x, s);
        }
    }
}
int Search1(int k) {
    int l = 1, r = g, mid, ans = g + 1;
    while (l <= r) {
        mid = (l + r) >> 1;
        if (a[mid] >= k) 
            ans = mid, r = mid - 1;
        else 
            l = mid + 1;
    }
    return ans;
}
int Search2(int k) {
    int l = 1, r = g, mid, ans = 0;
    while (l <= r) {
        mid = (l + r) >> 1;
        if (a[mid] <= k) 
            ans = mid, l = mid + 1;
        else 
            r = mid - 1;
    }
    return ans;
}
signed main() {
    cin >> n >> g >> k;
    for (int i = 1; i <= g; i++) cin >> a[i];
    sort(a + 1, a + g + 1);
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        add(u, v);
        add(v, u);
        deg[u]++, deg[v]++;
        if (i == 1) 
            p = u, q = v;
    }
    mul[p][0] = 1, mul[q][1] = 1;
    dfs(p, 0, 0);
    dfs(q, 0, 1);
    int ans = 0;
    for (int i = 1; i <= n; i++) {
        if (deg[i] != 1) 
            continue;
        int K = mul[i][dist[i][0] > dist[i][1]];
        int L = Search1(K * k), R = Search2(K * (k + 1) - 1);
        ans += (R - L + 1);
    }
    cout << ans * k << "\n";
    return 0;
}
```
