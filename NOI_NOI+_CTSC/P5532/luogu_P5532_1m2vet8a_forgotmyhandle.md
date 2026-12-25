怎么题解区里全是差分约束。

[洛谷传送门](https://www.luogu.com.cn/problem/P5532)

## 分析

考虑对于每个连通块标号。每个连通块向处在其直接上方的所有连通块连边，边权是这两个连通块有直接上下关系的最小距离。假设最下层也有一个连通块，以最下层的连通块为源点跑最短路，每个连通块代表的点的距离即为其在结束的时候下落的距离。于是可以求出最后的情况。

本质上是当所有连通块都没有接触地面时，每次每个连通块下落一格，每两个连通块间相对距离不变，在图上体现为所有与源点相连的边边权减少 $1$。当一个点与源点距离为 $0$ 时，代表这个连通块落地，成为新的“源点”，然后以此类推，直到所有连通块落地。可以发现这样的情况下每个点停下时下落的距离就是源点到它的最短路。

## 代码
```cpp
#include <iostream>
#include <string.h>
#include <queue>
#include <map>
using namespace std;
int n, m;
bool a[10000005];
int f(int x, int y) { return x * m + y; }
int v[10000005];
int ncnt;
void dfs(int x, int y, int id) {
    if (!x || !y || x > n || y > m) 
        return;
    v[f(x, y)] = id;
    a[f(x, y)] = 0;
    if (a[f(x - 1, y)]) 
        dfs(x - 1, y, id);
    if (a[f(x + 1, y)]) 
        dfs(x + 1, y, id);
    if (a[f(x, y - 1)]) 
        dfs(x, y - 1, id);
    if (a[f(x, y + 1)]) 
        dfs(x, y + 1, id);
}
map<pair<int, int>, int> mp;
int head[10000005], nxt[20000005], to[20000005], ew[20000005], ecnt;
void add(int u, int v, int ww) { to[++ecnt] = v, nxt[ecnt] = head[u], head[u] = ecnt, ew[ecnt] = ww; };
int ans[10000005];
struct node {
    int x, dis;
};
bool operator<(node a, node b) { return a.dis > b.dis; }
priority_queue<node> q;
int dist[10000005];
bool vis[10000005];
void dijkstra(int S) {
    q.push((node) { S, 0 });
    memset(dist, 63, sizeof dist);
    dist[S] = 0;
    while (!q.empty()) {
        node tmp = q.top();
        q.pop();
        int x = tmp.x;
        if (vis[x]) 
            continue;
        vis[x] = 1;
        for (int i = head[x]; i; i = nxt[i]) {
            int v = to[i];
            if (dist[v] > dist[x] + ew[i]) 
                q.push((node) { v, dist[v] = dist[x] + ew[i] });
        }
    }
}
int main() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        string str;
        cin >> str;
        for (int j = 1; j <= m; j++) 
            a[f(i, j)] = (str[j - 1] == '#');
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) 
            if (a[f(i, j)] && !v[f(i, j)]) 
                dfs(i, j, ++ncnt);
    }
    for (int j = 1; j <= m; j++) {
        int lclr = -1, lpos = -1;
        for (int i = 1; i <= n; i++) {
            if (v[f(i, j)] != 0) {
                int c = v[f(i, j)];
                if (lclr != c && lclr != -1) {
                    pair<int, int> p = make_pair(c, lclr);
                    if (!mp.count(p)) 
                        mp[p] = i - lpos - 1;
                    else 
                        mp[p] = min(mp[p], i - lpos - 1);
                }
                lclr = c, lpos = i;
            }
        }
        pair<int, int> p = make_pair(0, lclr);
        if (!mp.count(p)) 
            mp[p] = n - lpos;
        else 
            mp[p] = min(mp[p], n - lpos);
    }
    for (auto v : mp) 
        add(v.first.first, v.first.second, v.second);
    dijkstra(0);
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (v[f(i, j)]) 
                ans[f(i + dist[v[f(i, j)]], j)] = 1;
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) 
            cout << (ans[f(i, j)] ? '#' : '.');
        cout << "\n";
    }
    return 0;
}
```
