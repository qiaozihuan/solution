题意：给每个人匹配一个房子，使得每个人回家的路程之和最小。

容易证明对每个人寻找最近的房子的贪心思想是错误的。可以考虑将房子连上源点，人连上汇点，每个人到每个房子连边，计算最小费用最大流。

类似的二分图（或者网络流？）的建模套路还有将横纵坐标建点，原本的点当作边等等。

Dinic 貌似会写挂，调了好久还是改成了 EK。更多细节见代码注释。

```cpp
/*
Luogu P10943 Going Home
https://www.luogu.com.cn/problem/P10943
*/
#include <iostream>
#include <queue>
#include <cstring>
#define INF 1061109567
using namespace std;
const int N=205, M=10205;
int n, m, g, gh, gm, S, T;
int head[N], dep[N], dis[N], pre[N], idx=1, C, ans;
bool vis[N];
struct edge {
    int to, nxt, w, c;
}e[M*2];
struct point { // 记录人或房子坐标的点
    int x, y;
    point(int x=0, int y=0) {
        this->x=x;
        this->y=y;
    }
}house[105], men[105];
void add_edge(int u, int v, int w, int c) {
    e[++idx].to=v;
    e[idx].w=w;
    e[idx].c=c;
    e[idx].nxt=head[u];
    head[u]=idx;
    e[++idx].to=u;
    e[idx].w=0;
    e[idx].c=-c;
    e[idx].nxt=head[v];
    head[v]=idx;
}
int dist(int ih, int im) { // 求编号为ih的房子与编号为im的人之间距离
    return abs(house[ih].x-men[im].x) + abs(house[ih].y-men[im].y);
}
int min2(int x, int y) {
    return x<y ? x : y;
}
void init() {
    for (int i=1;i<N;i++) head[i]=0;
    idx=1, gh=0, gm=0, ans=0, C=0;
}
bool spfa() {
    memset(dis, 0x3f, sizeof(dis));
    dis[S]=0;
    queue<int>q;
    q.push(S);
    while (!q.empty()) {
        int x=q.front();
        q.pop();
        vis[x]=false;
        for (int i=head[x]; i; i=e[i].nxt) {
            int to=e[i].to;
            if (dis[to] > dis[x]+e[i].c && e[i].w) {
                dis[to] = dis[x]+e[i].c;
                pre[to] = i;
                if (!vis[to]) {
                    vis[to]=true;
                    q.push(to);
                }
            }
        }
    }
    return dis[T] != INF;
}
void EK() {
    while (spfa()) {
        int min_flow=INF;
        for (int walker=T; walker!=S; walker=e[pre[walker]^1].to)
            min_flow = min2(min_flow, e[pre[walker]].w);
        for (int walker=T; walker!=S; walker=e[pre[walker]^1].to) {
            e[pre[walker]].w -= min_flow;
            e[pre[walker]^1].w += min_flow;
            C += e[pre[walker]].c*min_flow;
        }
    }
}
void GoHome() {
    init();
    cin >> n >> m;
    if (n+m == 0) return;
    char temp;
    for (int i=1;i<=n;i++)
        for (int j=1;j<=m;j++) {
            cin >> temp;
            // gh gm 分别记录房子和人总数
            if (temp=='H') house[++gh]=point(i, j);
            else if (temp=='m') men[++gm]=point(i, j);
        }
    g=gh; // g：匹配的数量
    S=1, T=1+g+g+1;
    // 源点向每个房子连边，边权为1表示房子只能容纳一个人
    for (int i=1;i<=g;i++) add_edge(1, 1+i, 1, 0);
    // 每个人向汇点连边，边权为1表示一个人只能属于一个房子
    for (int i=1;i<=g;i++) add_edge(1+g+i, T, 1, 0);
    for (int i=1;i<=g;i++)
        for (int j=1;j<=g;j++)
            add_edge(1+i, 1+g+j, 1, dist(i, j));
    EK();
    cout << C << "\n";
    GoHome();
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    GoHome();
}
```
