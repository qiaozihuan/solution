之前学二分图的时候就很惊讶于将原图拆点的最大匹配转化，直到刷网络流的时候再次遇到这个问题。其实方案输出无论是网络流还是二分图都是同样的原理，但是感觉现有的资料都很少有仔细解释其正确性和本质的，就自己思考出了一种解释。

* 首先我们假设现在原图内每个点都是一条路径，此时最少路径数为 $n$。

* 考虑合并路径，现有两条路径 $s \rightsquigarrow t$ 和 $s' \rightsquigarrow t'$，当且仅当 $t$ 与 $s'$ 之间有边 $(t, s')$ 相连才能合并这两条路径。也就是说，只有**两条路径首尾相连**的时候可以合并。

* 现在考虑将点 $u$ 拆为出点 $u$ 和入点 $u + n$，当我们在 $u, v$ 之间连边的时候，在新图上我们连 $u, v + n$；并将源点 $S$ 和所有 $u$ 连边，所有 $u + n$ 和汇点 $T$ 连边。初始时设所有边的容量为 $1$。

  我们思考一次增广代表着什么。增广的时候，相当于找到一条从左部点 $s$ 到右部点 $t$ 的**长为奇数的交错路径，也就是二分图匹配中的增广路**（交错路径由未匹配边——匹配边——未匹配边交错构成，若交错路径长度为 $2l + 1$，第奇数条边为未匹配边，第偶数条边为匹配边，未匹配边比匹配边多一条，只是网络流中的匹配边是满流边的反向边），而找到一条增广路**相当于将所有满流边的反向边（即匹配边）所连接两条路径之间的合并关系取消，无流边（即未匹配边）所连接的两条路径合并**，又因为未匹配边比匹配边多一条，那么这样就可以保证**每次增广都能多合并一组路径，每次使路径条数减少 $1$**。那么说明只要我们求出的是最大流（最大匹配），那么一定是使得合并的路径最多，所以最后的最少路径数 $minpath = n - maxflow$。

  比如下面这个图，选出增广路径 $1 \rightarrow 6 \rightarrow 3 \rightarrow 8$，相当于分别合并以 $1$ 结尾和以 $2$ 开头，以 $3$ 结尾和以 $4$ 开头的路径，取消对以 $2$ 开头和以 $3$ 结尾的路径的合并。

  ![](https://pic.imgdb.cn/item/64aab3c31ddac507ccceebbb.png)

* 接下来考虑如何输出方案。首先我们需要找出所有的起点，什么样的点会是起点？如果对于右部点 $u$，存在满流边 $(v, u)$，那么说明 $v$ 在所选出的某条路径上肯定是 $u - n$ 的前驱（因为在最大流过程中合并了以 $v$ 结尾和以 $u - n$ 开头的路径），$u - n$ 就肯定不是路径的起点。所以**如果 $u - n$ 是路径的起点，那么没有流量经过点 $u$，也就是说边 $(u, T)$ 流量为 $0$。** 于是所有满足 $(i + n, T)$ 流量为 $0$ 的点 $i$ 都是路径起点。

  确定了路径起点，我们就来解决对于某个特定起点 $i$ 如何找以 $i$ 为起点的路径。如果边 $(i, j)$ 是满流边，那么说明点 $j - n$ 在路径上是点 $i$ 的后继。所以我们只需要对于 $i$ 找出这样的 $j$，然后再以 $j - n$ 为起点往后找满流边所连接的后继（对于每个 $i$，这样的 $j$ 肯定也是唯一的，因为二分图中我们每条正向边的容量都只有 $1$）。记得在 dfs 的时候先输出点 $i$ 并且把路径上的所有点都打上标记防止反复输出（以保证路径不交）。

所有的分析证明都是自己想的，如有错误请指出。

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <cmath>
#include <queue>
#include <vector>
#define ll long long
#define pii pair<int, int>
#define mr make_pair
using namespace std;
const int N = 305, M = 2e4 + 5;
int n, m, cnt = 1, to[M], limit[M], nxt[M], head[N], cur[N], dis[N], dy[N];
bool vis[N];
queue <int> q;
vector <int> Sena; //存起点

void AddEdge(int u, int v, int w) {
    to[++cnt] = v, limit[cnt] = w, nxt[cnt] = head[u], head[u] = cnt;
    to[++cnt] = u, limit[cnt] = 0, nxt[cnt] = head[v], head[v] = cnt;
    return ;
}

int Augmenting(int u, int rest, int t) {
    if(u == t) return rest;
    int ret = 0;
    for (int i = cur[u]; i && rest; i = nxt[i]) {
        cur[u] = i;
        int v = to[i], c = min(rest, limit[i]);
        if(dis[v] == dis[u] + 1 && c) {
            int f = Augmenting(v, c, t);
            rest -= f, ret += f;
            limit[i] -= f, limit[i ^ 1] += f;
        }
    }
    if(!ret) dis[u] = -1;
    return ret;
}

int MaxFlow(int s, int t) {
    int maxflow = 0;
    while(1) {
        memset(dis, -1, sizeof(dis));
        memcpy(cur, head, sizeof(head));
        while(!q.empty()) q.pop();
        q.push(s), dis[s] = 0;
        bool Shu = 0;
        while(!q.empty()) {
            if(Shu) break;
            int u = q.front(); q.pop();
            for (int i = head[u]; i; i = nxt[i]) {
                int v = to[i];
                if(limit[i] && dis[v] == -1) {
                    dis[v] = dis[u] + 1;
                    if(v == t) {
                        Shu = 1; break;
                    }
                    q.push(v);
                }
            }
        }
        if(dis[t] == -1) return maxflow;
        maxflow += Augmenting(s, 1e9, t);
    }
}

void Ritsu(int u) { //找以 u 开头的路径
    printf("%d ", u);
    vis[u] = 1;
    for (int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        if(v > n && v <= 2 * n && !limit[i] && !vis[v - n]) {
            Ritsu(v - n);
        }
    }
    return ;
}

void Oukawa() { //输出方案
    for (int i = 1 + n; i <= 2 * n; ++i) {
        if(limit[dy[i]] == 1) Sena.push_back(i - n);
    }
    for (int i = 0; i < Sena.size(); ++i) {
        Ritsu(Sena[i]); puts("");
    }
    return ;
}

int main() {
    scanf("%d %d", &n, &m);
    for (int i = 1; i <= m; ++i) {
        int u, v; scanf("%d %d", &u, &v);
        AddEdge(u, v + n, 1);
    }
    int s = 2 * n + 1, t = 2 * n + 2;
    for (int i = 1; i <= n; ++i) {
        AddEdge(s, i, 1);
        AddEdge(i + n, t, 1);
        dy[i + n] = cnt - 1;
    }
    int ans = n - MaxFlow(s, t);
    Oukawa();
    printf("%d\n", ans);
    return 0;
}
```
