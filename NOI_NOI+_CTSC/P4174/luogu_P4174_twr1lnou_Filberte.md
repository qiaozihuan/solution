[题目传送门 ](https://www.luogu.com.cn/problem/P4174)

## 思路

首先你需要知道一个经典问题：最大权闭合子图。

问题描述：给定一个无向图 $G = (V,E)$，点有点权，求这个图的**最大权闭合子图**。闭合子图：选了任意一个点，就必须选它的全部后继。

考虑最小割构图，将原图中的边都设置成流量无穷大的边，另立源点和汇点。对于点 $u$，若其点权为正，则源点向其连边，否则向汇点连边。流量均为点权的绝对值。

结论：在新图中，设正权值和为 $w$，最小割为 $c$，则答案为 $w - c$。具体证明可以参考胡伯涛的集训队论文《最小割模型在信息学竞赛中的应用》。

有了以上的基础，看着一题就简单了。对于一个客户，其依赖于两个不同的中转站，相当于这两个中转站是它的后继。而中转站就是出度为 $0$ 的点。至此，我们把问题转化成了最大权闭合子图。

网络流嘛，复杂度玄学一点正常。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 55050;
int n, m;
const int s = 0, t = N - 1, inf = 2e9;
struct {
    int to, nxt, w;
}e[N << 3];int h[N], idx = 1;
void add(int u, int v, int w){
    e[++idx] = {v, h[u], w};h[u] = idx;
    e[++idx] = {u, h[v], 0};h[v] = idx; 
}
int d[N], cur[N];
bool bfs(){
    memset(d, 0, sizeof(d));
    memcpy(cur, h, sizeof(h));
    queue<int> q;q.push(s);d[s] = 1;
    while(!q.empty()){
        int u = q.front();q.pop();
        for(int i = h[u];i;i = e[i].nxt){
            int v = e[i].to;
            if(!d[v] && e[i].w){
                d[v] = d[u] + 1;
                q.push(v);
                if(v == t) return 1;
            }
        }
    }
    return 0;
}
int dfs(int u, int flow){
    if(u == t) return flow;
    int sum = 0;
    for(int &i = cur[u];i;i = e[i].nxt){
        int v = e[i].to;
        if(d[v] == d[u] + 1 && e[i].w){
            int gt = dfs(v, min(flow, e[i].w));
            e[i].w -= gt, e[i ^ 1].w += gt;
            flow -= gt, sum += gt;
            if(!flow) break;
        }
    }
    if(!sum) d[u] = 0;
    return sum;
}
int dinic(){
    int sum = 0;
    while(bfs()) sum += dfs(s, inf);
    return sum;
}
int main(){
    cin >> n >> m;
    for(int i = 1, x;i <= n;i++){
        cin >> x;
        add(i, t, x);
    }
    int ans = 0;
    for(int i = 1, x, y, z;i <= m;i++){
        cin >> x >> y >> z;
        add(s, i + n, z);
        add(i + n, x, inf);
        add(i + n, y, inf);
        ans += z;
    }
    ans -= dinic();
    cout << ans << endl;
}
```
