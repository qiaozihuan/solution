## 分析
每条边设一个流量下界 $1$，直接跑有源汇上下界最小流即可。跑法就是先转无源汇求出一个可行流，然后删去所有附加边，再在跑完可行流的残量网络上从原图的汇点向原图的源点跑一遍最大流，将可行流流量减去最大流流量即为答案。实际上第二遍跑的最大流可以视为要退掉尽量多地流量，使得剩下的尽量少。

另外，这个题虽然没给边数限制，但是经过实测，边数并不会超过 $10^4$。

## 代码
```cpp
#include <iostream>
#include <queue>
#define int long long
using namespace std;
const int inf = 2147483647;
int n;
int S, T;
int head[5005], nxt[5000005], to[5000005], res[5000005], ecnt = 1;
int cur[5005];
void add(int u, int v, int ww) {
    to[++ecnt] = v, nxt[ecnt] = head[u], head[u] = ecnt, res[ecnt] = ww;
    to[++ecnt] = u, nxt[ecnt] = head[v], head[v] = ecnt, res[ecnt] = 0;
}
int in[5005], out[5005];
void add(int u, int v, int l, int r) {
    add(u, v, r - l);
    in[v] += l;
    out[u] += l;
}
queue<int> q;
int dep[5005];
bool bfs() {
    for (int i = 1; i <= n + 2; i++) dep[i] = -1;
    dep[S] = 1;
    q.push(S);
    while (!q.empty()) {
        int x = q.front();
        q.pop();
        for (int i = head[x]; i; i = nxt[i]) {
            int v = to[i];
            if (res[i] && dep[v] == -1) {
                dep[v] = dep[x] + 1;
                q.push(v);
            }
        }
    }
    return (dep[T] != -1);
}
int dfs(int x, int flow) {
    if (x == T) 
        return flow;
    int ret = 0;
    for (int i = cur[x]; i && flow; i = nxt[i]) {
        cur[x] = i;
        int v = to[i];
        if (dep[v] == dep[x] + 1 && res[i]) {
            int tmp = dfs(v, min(flow, res[i]));
            if (tmp) {
                res[i] -= tmp;
                res[i ^ 1] += tmp;
                flow -= tmp;
                ret += tmp;
            }
        }
    }
    if (!ret) 
        dep[x] = -1;
    return ret;
}
int dinic() {
    int ret = 0;
    while (bfs()) {
        for (int i = 1; i <= n + 2; i++) cur[i] = head[i];
        ret += dfs(S, inf);
    }
    return ret;
}
signed main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    cin >> n;
    S = n + 1, T = n + 2;
    for (int i = 1; i < n; i++) {
        int k;
        cin >> k;
        while (k--) {
            int v;
            cin >> v;
            add(i, v, 1, inf);
        }
    }
    int rec = ecnt;
    add(n, 1, 0, inf);
    for (int i = 1; i <= n; i++) {
        if (in[i] > out[i]) 
            add(S, i, in[i] - out[i]);
        if (in[i] < out[i]) 
            add(i, T, out[i] - in[i]);
    }
    dinic();
    int f1 = res[rec + 2];
    for (int i = rec + 1; i <= ecnt; i++) res[i] = 0;
    S = n, T = 1;
    cout << f1 - dinic() << "\n";
    return 0;
}
```
