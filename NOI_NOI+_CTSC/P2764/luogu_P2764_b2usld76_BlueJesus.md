注意到题解区没有费用流做法，可以用 $O(2 h)$ 时间复杂度发一篇 SSP 题解补充思路。

---
假设你现在要回家，有一条近路，一条远路。  
此时，你大概率会选择近路，如果你想锻炼身体，可能也会选择远路。  
那如果你现在得到消息，远路上有一张百元大钞，你还会选择走近路吗？

---
下文简记出点为 $u$、入点为 $v$、费用为 $w$、容量为 $c$ 的边为 $(u,v,w,c)$，源点为点 $S$，汇点为 $T$。  
考虑到对于任意一点 $P$，其只能被一条路径覆盖，果断拆点为 $P_1,P_2$，连接 $(P_1,P_2,0,1)$。一条路径可以从任意点开始或结束，所以连接 $(S,P_1,0,1)$，$(P_2,T,0,1)$，如图所示。
![](https://cdn.luogu.com.cn/upload/image_hosting/7eigfuiz.png)  
然后我们给源点加上 "限流器"。首先枚举最小路径数 $p$。添加特殊点 $S^{'}$，然后从 $S$ 向 $S^{'}$ 连边 $(0,p)$，并以 $S^{'}$ 代替 $S$ 参与建图。所以，示意图中的点 $S$ 其实指点 $S^{'}$。实际上，我们只需在 $p \leftarrow p+1$ 时添加 $(S,S^{'},0,1)$ 即可。   

但这样做有一个问题：流不会自发的走尽量多的点，就像这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/t3mvsd6f.png)  
很明显，我们希望它走的是 $S \rightarrow P_1 \rightarrow P_2 \rightarrow Q_1 \rightarrow Q_2 \rightarrow T$。这样做无法保证路径数最小，所以是错误的。
~~（那你讲它干嘛）~~

---
归根结底，这样做的错因就是因为点上没有“百元大钞”，所以流不会自发的走尽量多的点。
那我们加上不就行了？
现在，我们考虑将点内连边改为 $(P_1,P_2,-1,1)$，就像这样：![](https://cdn.luogu.com.cn/upload/image_hosting/f5ldvxhm.png)  
注意到我们跑的是费用流。如果我就是一条流，我当然可以在任意一点回到 $T$。可如果多跑几个点，费用就会更小，那我为什么不去呢？反正跑完还能回到 $T$。  
在路径数固定为 $p$ 的情况下，最大流一定为 $p$。若费用最小，则流经过的点数最多。当费用为 $-n$ 时，$p$ 即为所求。  
题目还要求输出路径。可以通过遍历残量网络实现，这里不再赘述。  
该算法时间复杂度上界为 $O(n^2m)$，但很难跑满，实测为 4~6 ms。

---

代码如下：
```cpp
#include <iostream>
#include <queue>
#define int long long
using namespace std;

int n, m, path;

namespace Fee{
    const int MXN = 5e3 + 5;
    const int MXM = 1e5 + 4;
    const int INF = 1e16 + 1;
    int n, s, t, ans, ecnt = 1;
    int head[MXN], dis[MXN], cur[MXN], nxt[MXM], to[MXM], f[MXM], w[MXM];
    bool vis[MXN], inq[MXN];
    //f: can cha  w : fee

    void add_edge(int u, int v, int fee, int capa){
        nxt[++ecnt] = head[u];
        to[ecnt] = v;
        w[ecnt] = fee;
        f[ecnt] = capa;
        head[u] = ecnt;
        nxt[++ecnt] = head[v];
        to[ecnt] = u;
        w[ecnt] = -fee;
        f[ecnt] = 0;
        head[v] = ecnt;
    }

    bool SPFA(){
        for (int i = 1; i <= n; i += 1)
            cur[i] = head[i], dis[i] = INF;
        queue<int> q;
        q.push(s);
        inq[s] = true, dis[s] = 0;
        while (!q.empty()){
            int u = q.front(); q.pop();
            inq[u] = false;
            for (int e = head[u]; e; e = nxt[e]){
                #define v to[e]
                if (dis[u] + w[e] < dis[v] && f[e]){
                    dis[v] = dis[u] + w[e];
                    if (!inq[v]) inq[v] = true, q.push(v);
                }
                #undef v
            }
        }
        return dis[t] != INF;
    }

    int DFS(int u, int k){
        if (u == t) return k;
        int used = 0;
        vis[u] = true;
        for (int e = cur[u]; e; e = nxt[e]){
            #define v to[e]
            cur[u] = e;
            if ((!f[e])|| vis[v] || dis[v] != dis[u] + w[e]) continue;
            int cst = DFS(v, min(f[e], k - used));
            if (!cst) dis[v] = INF;
            used += cst; f[e] -= cst; f[e ^ 1] += cst;
            ans += cst * w[e];
            if (used == k) break;
            #undef v
        }
        vis[u] = false;
        return used;
    }

    int SSP(){
        int flow = 0;
        while (SPFA()) 
            flow += DFS(s, INF);
        return flow;
    }

    void search(int u){
        if (2 * u + 1 == n) return;
        cout << u << ' ';
        for (int e = head[2 * u + 2]; e; e = nxt[e]){
            #define v to[e]
            if (f[e]) continue;
            int pos = (v - 1) / 2;
            search(pos);
            break;
            #undef v
        }
    }

    void print(){
        for (int e = head[2]; e; e = nxt[e]){
            if (to[e] == 1 || f[e]) continue;
            search((to[e] - 1) / 2);
            cout << '\n';
        }
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin >> n >> m;
    Fee::n = 2 * n + 3;
    Fee::s = 1;
    Fee::t = 2 * n + 3;
    for (int i = 1; i <= n; i += 1){
        Fee::add_edge(2 * i + 1, 2 * i + 2, -1, 1);
        Fee::add_edge(2, 2 * i + 1, 0, 1);
        Fee::add_edge(2 * i + 2, 2 * n + 3, 0, 1);
    }
    for (int i = 1, u, v; i <= m; i += 1){
        cin >> u >> v;
        Fee::add_edge(2 * u + 2, 2 * v + 1, 0, 1);
    }

    for (path = 1; path <= n; path += 1){
        Fee::add_edge(1, 2, 0, 1);
        Fee::SSP();
        if (Fee::ans == -n){
            Fee::print();
            cout << path;
            return 0;
        }
    }
    return 0;
}
```
如果您有问题，欢迎在评论区指出。
