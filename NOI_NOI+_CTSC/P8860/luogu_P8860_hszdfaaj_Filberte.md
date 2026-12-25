此题中，对于任意一条边而言，只有第一次删除尝试是有效的，原因如下：若这条边在第一次删除尝试中就被删除了，每条边只能被删一次，那么之后的尝试肯定是无效的；若这条边在第一次删除尝试中没有被删除，则说明这条边已经是 $1$ 到 $n$ 的必经边了，后续无论如何操作，因为不会往图中加边，它一定还是必经边。

可以对于每条边 $e$ 求出 $t_e$，表示 $e$ 这条边第一次删除尝试的时刻。特别的，若这条边在 $q$ 次询问中都没有出现，令 $t_e = q + 1$，为每条边 $e$ 赋权 $t_e$。考虑最后会剩下哪一条路径，那么除了这条路径上以外所有边都可以删除。这条路径中， $t_e$ 最小的边应当最大（不妨设之为 $e_0$），否则会存在另一条路径，对于路径上所有边 $e$，均满足 $t_e > t_{e_0}$，因此在尝试删去 $e_0$ 时，若删去 $e_0$，仍存在 $1$ 到 $n$ 的路径，$e_0$ 不是此时的必经边。采用归纳法可以证明，路径中 $t_e$ 次小的边也应当最大，以此类推。所以原问题转化为在原图上寻找一条字典序最大的路径。

这个问题的常规解法是使用迪杰斯特拉算法，通过维护可持久化值域线段树的方式，借助哈希比较两个点哪一个更优。具体的，通过二分加哈希算出两条路径是从第 $x$ 位开始不同，然后在两棵主席树上对应找出前 $x$ 位，判断哪一边权值更小即可，$d_u + w \rightarrow d_v$ 的更新就是把 $v$ 先设成 $u$ 的状态，再往第 $w$ 位上增加一个 $1$，这是主席树易于维护的。该算法的复杂度为 $O(m\log n \log q)$。

但在本题中，需要关注的边的**边权两两不同**。因此可以采取一个更妙的方法：类似迪杰斯特拉，令目前已经扩展到的点集为 $S$，每次找一条权值最大的边 $(u,v)$，使得 $u \in S$ 且 $v \not\in S$，用 $d_u + w$ 更新 $d_v$，此算法的正确性证明可以参照[大佬的题解](https://www.luogu.com.cn/article/qnh1oy15)。此算法的复杂度为 $O(m\log n)$，省去了在可持久化值域线段树上二分这一步，且代码实现较为简洁。

这里提供第二种解法的代码。
```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 100;
bool vis[N];
int t[N];
int n, m, q;
int rsc[N], eid[N], qs[N];
struct Edge{
    int to, id, nxt;
}e[N];int h[N], idx;
void add_edge(int u, int v, int i){e[++idx] = {v, i, h[u]};h[u] = idx;}
bool ban[N], first_vis[N];
int main(){
    // freopen("a.in","r",stdin);
    // freopen("a.out","w",stdout);
    cin >> n >> m >> q;
    for(int i = 1;i <= m;i++){
        int u, v;
        cin >> u >> v;
        t[i] = q + 1;
        add_edge(u, v, i);
    }
    for(int i = 1;i <= q;i++){
        int x;cin >> x;
        qs[i] = x;
        if(t[x] == q + 1){first_vis[i] = 1;t[x] = i;}   
    }
    priority_queue<pair<int, int>> pq;
    pq.push({0, 1});
    while(!pq.empty()){
        int u = pq.top().second;pq.pop();
        if(vis[u]) continue;
        vis[u] = 1;if(u == n) break; 
        for(int i = h[u];i;i = e[i].nxt){
            int v = e[i].to, w = t[e[i].id];
            if(!vis[v] && w > t[eid[v]]){
                rsc[v] = u;
                eid[v] = e[i].id;
                pq.push({t[eid[v]], v});
            }
        }
    }
    for(int u = n;u != 1;u = rsc[u]) ban[eid[u]] = 1;
    for(int i = 1;i <= q;i++) printf("%d\n",(first_vis[i] && !ban[qs[i]]) ? 1 : 0);
    return 0;
}
```
