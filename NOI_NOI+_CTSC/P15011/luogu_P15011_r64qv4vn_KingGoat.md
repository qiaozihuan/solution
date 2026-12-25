简单图论，但是我不会图论。

首先发现答案是有单调性的，那么直接考虑先二分一下，题目转化为对于一个 $x$ 判断在 $x$ 的时间内，能不能让每个点都走到目标点，因为目标点个数很少，容易想到对每个目标点预处理一遍最短路。

那么一次判断显然可以给能到达目标点的点和目标点连边，容易发现会形成一张二分图，然后就相当于一个判断二分图带权匹配能不能取最大值，可以建一个超级源点和超级汇点，对于每条边设置容量跑网络流，用 Dinic 可以跑过去，但是我卡了很久，都会超时一个点。

考虑更好的做法，可以把二分图拆点后用 Hall 定理转化，即任意一个子集大小小于等于邻域，因为右部点个数很少，直接暴力枚举，算邻域大小枚举子集复杂度不对，用高维前缀和处理即可。

```cpp

#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 5;
const int M = 20;
const int inf = 1000000000000000000;
int n, m, s, x, y, w, p[N], t[M], c[M], dis[M][N], ans = - 1, cnt, total;
int f[1 << 20], cap[1 << 20];
bool vis[N];
struct Node {
    int v, w;
    bool operator < (const Node & a) const {
        return w > a.w;
    }
};
vector<Node> G[N];
vector<int> cand;

namespace io {
    const int SZ = 1 << 20;
    char buf[SZ];
    int len = 0, pos = 0;
    inline char gc () {
        if (pos == len) {
            len = fread(buf, 1, SZ, stdin);
            pos = 0;
            if (! len) return 0;
        }
        return buf[pos ++];
    }
    inline int read () {
        int x = 0, f = 1;
        char ch = gc();
        while (ch < '0' || ch > '9') {
            if (ch == '-') f = - 1;
            ch = gc();
        }
        while (ch >= '0' && ch <= '9') {
            x = x * 10 + ch - '0';
            ch = gc();
        }
        return x * f;
    }
}

void dijkstra (int s, int idx) {
    priority_queue<Node> Q;
    for (int i = 1; i <= n; ++ i) {
        vis[i] = 0;
        dis[idx][i] = inf;
    }
    dis[idx][s] = 0;
    Q.push((Node){s, 0});
    while (! Q.empty()) {
        int tmp = Q.top().v;
        Q.pop();
        if (vis[tmp]) continue;
        vis[tmp] = 1;
        for (int i = 0; i < G[tmp].size(); ++ i) {
            int x = G[tmp][i].v, y = G[tmp][i].w;
            if (dis[idx][x] > dis[idx][tmp] + y) {
                dis[idx][x] = dis[idx][tmp] + y, Q.push((Node){x, dis[idx][x]});
            }
        }
    }
}

bool check (int lim) {
    for (int i = 0; i < total; ++ i) f[i] = 0;
    for (int i = 1; i <= n; ++ i) {
        if (p[i] == 0) continue;
        int mask = 0;
        for (int j = 1; j <= s; ++ j) {
            if (dis[j][i] <= lim) mask |= (1 << (j - 1));
        }
        if (mask == 0) return 0;
        f[mask] += p[i];
    }
    for (int j = 0; j < s; ++ j) {
        for (int mask = 0; mask < total; ++ mask) {
            if (mask & (1 << j)) f[mask] += f[mask ^ (1 << j)];
        }
    }
    for (int mask = 0; mask < total; ++ mask) {
        if (f[mask] > cap[mask]) return 0;
    }
    return 1;
}

signed main () {
    n = io::read(), m = io::read(), s = io::read();
    for (int i = 1; i <= n; ++ i) {
        p[i] = io::read(), cnt += p[i];
    }
    for (int i = 1; i <= m; ++ i) {
        x = io::read(), y = io::read(), w = io::read();
        G[y].push_back((Node){x, w});
    }
    for (int i = 1; i <= s; ++ i) {
        t[i] = io::read(), c[i] = io::read();
        dijkstra(t[i], i);
    }
    cand.push_back(0);
    for (int i = 1; i <= s; ++ i) {
        for (int j = 1; j <= n; ++ j) {
            if (p[j] > 0 && dis[i][j] < inf) cand.push_back(dis[i][j]);
        }
    }
    sort(cand.begin(), cand.end());
    cand.erase(unique(cand.begin(), cand.end()), cand.end());
    total = 1 << s;
    for (int mask = 1; mask < total; ++ mask) {
        int j = __builtin_ctz(mask);
        cap[mask] = cap[mask ^ (1 << j)] + c[j + 1];
    }
    int l = 0, r = (int)cand.size() - 1;
    while (l <= r) {
        int mid = l + r >> 1;
        if (check(cand[mid])) {
            ans = cand[mid], r = mid - 1;
        } else {
            l = mid + 1;
        }
    }
    printf("%lld\n", ans);
    return 0;
}
