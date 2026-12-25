[原题传送门](https://www.luogu.com.cn/problem/P3288)

看到容量的增加，很容易想到网络流的退流和增广。

所以，可以把增加容量看成 $u \to v$ 连接一条 $b + d$ 的边（$b$ 扩容费用，$d$ 维护费用），减少容量看成 $v \to u$ 连接一条 $a - d$ 的边（$a$ 减容费用，$d$ 维护费用）。

这样就可以开心的跑网络流……了？不对，题目要求 $\frac{X - Y}{k}$，还要保留两位小数。

考虑分数规划。如果 $\frac{X - Y}{k} < mid$，那么 $X - Y < k \cdot mid$。

考虑 $X - Y$ 是什么。$Y = X + \sum w$，所以说 $-\sum w < k \cdot mid$。

又 $k$ 是经过的边数，也就是可以把 $mid$ 合并到每条边上，即 $-\sum_1^k (mid + w) < 0$。所以我们把每个边权加上 $mid$，然后跑 $\text{SPFA}$ 判负环，有负环答案往上调，$l = mid$，否则 $r = mid$。

时间复杂度 $O(nm \log V)$。代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e3 + 5, M = 3e3 + 5;

int n, m, u[M], v[M], a[M], b[M], c[M], d[M];

struct edge {
    int to, nxt; double w;
    edge() {}
    edge( int to, double w, int nxt ) : to( to ), nxt( nxt ), w( w ) {}
} e[M << 1];
int head[N], cnt;
void add( int u, int v, double w ) { e[++cnt] = edge( v, w, head[u] ), head[u] = cnt; }

void prework( double k ) {
    cnt = 0;
    memset( head, 0, sizeof head );
    for( int i = 1; i <= m; ++i ) {
        if( c[i] ) add( v[i], u[i], k + a[i] - d[i] );
        add( u[i], v[i], k + b[i] + d[i] );
    }
}

int vis[N], inq[N];
double dis[N];

bool spfa() {
    queue<int> q;
    q.push( n + 1 );
    memset( vis, 0, sizeof vis );
    memset( inq, 0, sizeof inq );
    for( int i = 1; i <= n + 2; ++i ) dis[i] = 1e9;
    dis[n + 1] = 0;
    while( !q.empty() ) {
        int u = q.front(); q.pop();
        inq[u] = 0;
        for( int i = head[u]; i; i = e[i].nxt ) {
            int v = e[i].to;
            if( dis[u] + e[i].w < dis[v] ) {
                dis[v] = dis[u] + e[i].w;
                if( !inq[v] ) {
                    inq[v] = 1;
                    q.push( v );
                    vis[v]++;
                    if( vis[v] > n ) return 1;
                }
            }
        }
    }
    return 0;
}

int main(){
    scanf( "%d%d", &n, &m );
    for( int i = 1; i <= m; ++i )
        scanf( "%d%d%d%d%d%d", &u[i], &v[i], &a[i], &b[i], &c[i], &d[i] );
    double l = 0, r = 1e9;
    while( r - l >= 1e-5 ) {
        double mid = 0.5 * ( l + r );
        prework( mid );
        if( spfa() ) l = mid;
        else r = mid;
    }
    printf( "%.2lf", l );
    return 0;
}
```
