[原题传送门](https://www.luogu.com.cn/problem/P7624)

考虑差分约束[^1]。

[^1]:不会的可以出门左转[差分约束](https://oi-wiki.org/graph/diff-constraints/)。

考虑变成前缀和的形式，$d_i$ 表示第 $1$ 站到第 $i$ 站的长度。

这样，如果设 $C$ 为周长，那么从 $l$ 到 $r$ 站的长度就是 $d_r - d_l$，$r$ 到 $l$ 站的长度就是 $d_l + C - d_r$[^2]。

[^2]:这里 $l < r$。

这样就能快乐地差分约束了：

- 操作 $1$：$S \to T$ 的长度 $\ge L$。

  - $S < T$

  那么 $d_T - d_S \ge L$，两边同乘 $-1$ 得 $d_S - d_T \le -L$，所以 $T \to S$ 加一条 $-L$ 的边。

  - $S > T$

  那么 $d_T + C - d_S \ge L$，移向并乘 $-1$ 得 $d_S - d_T \le C - L$，所以 $T \to S$ 加一条 $C - L$ 的边。

- 操作 $2$：$S \to T$ 的长度 $\le L$。

  这个推导过程类似，这里只展示结果，读者可自行推导。

  - $S < T, d_S - d_T \le L$。

  - $S > T, d_S - d_T \le L - C$。

另外，差分约束系统中还有前缀和的约束，即 $d_{i+1} - d_i \ge 1$，要从 $i + 1$ 到 $i$ 连接 $-1$ 边。同时，$d_1 + C - d_n \ge 1$，要 $1$ 往 $n$ 连 $C - 1$ 边。

这时候你就得到了一个带有未知数 $C$ 的边集了。接下来我们要二分出 $C$ 的最大值和最小值（这里以最大值为例讲解）：

假设我们二分出中间值 $mid$，那么把 $mid$ 带入 $C$ 跑负环。

- 没有负环：由于要求最大值，$l=mid$。（最小值就 $r=mid$）

- 有负环：（无论最大最小值都一样）

  此时负环的长度可以求出，一定为 $\sum L_i + k \cdot C$ 的形式。

  我们着重看 $C$ 的系数 $k$：

  - $k < 0$：那么增大 $C$ 反而会让负环更大，所以减小，$r = mid - 1$。

  - $k = 0$：$C$ 的变化与负环值无关，无解。[^3] 

  [^3]:然而题目中并不会出现这种情况（保证有解）。

  - $k > 0$：减小 $C$ 才会让负环更大，所以增大，$l = mid + 1$。

  这里由于取 $mid$ 这个值已经有负环了，所以需要 $+1/-1$。

求负环长度可以 $\text{SPFA}$ 的同时记录这个点是从哪个点松弛而来，当一个点入队 $n$ 次后再往回找就行了。

注意如果一个点入队了 $n$ 次，**它不一定在负环上**[^4]。但可以确定的是，松弛路径上一定能找到一个负环。

[^4]:考虑有多个长度差 $1$ 的负环连向一个点的情况。

然后输出两次二分的差值 $+1$。注意如果最大值是二分的上限（上限取 $10^{12}$，不能太高，太高可能溢出变成正环）说明这个 $C$ 可以取到正无穷，此时输出 $-1$。

时间复杂度 $O(n(n + m) \log V)$，其中 $V = 10^{12}$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 505, M = 505;
typedef long long ll;

struct ls{
    struct edge {
        int u, to, nxt, w; int bj;
        edge() {}
        edge( int u, int to, int w, int nxt, int bj ) : u( u ), to( to ), w( w ), nxt( nxt ), bj( bj ) {}
    } e[2 * N + M];
    int head[N], cnt;
    void add( int u, int v, int w, int bj ) { e[++cnt] = edge( u, v, w, head[u], bj ), head[u] = cnt; }
} G;

int n, m, vis[N], inq[N], lstw[N], lstu[N], diss[N];
bool vvis[N];
ll dis[N];

namespace FastIO{
    char OutputDevide = ' ';
    template<typename T>inline void read(T& x){T f=1;x = 0;char ch = getchar();while(ch<'0'||ch >'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9')x=x*10+ch-48,ch=getchar();x*=f;}
    template<typename T,typename ... Args>inline void read(T& x,Args& ...args){read(x),read(args...);}
    template<typename T>inline void write(T x){if(x<0){putchar('-'),write(-x);return;}if(x/10)write(x/10);putchar(x%10+48);}
    template<typename T,typename ... Args>inline void write(T x,Args ...args){write(x),putchar(OutputDevide),write(args...);}
};
using FastIO::read, FastIO::write;

//SPFA判负环
int spfa( ll C ) {
    queue<int> q;

    //多测不清空，_____
    memset( dis, 0x3f, sizeof dis );
    memset( vis, 0, sizeof vis );
    memset( inq, 0, sizeof inq );
    memset( lstu, 0, sizeof lstu );
    memset( lstw, 0, sizeof lstw );

    q.push( n + 1 );
    dis[n + 1] = 0;

    while( !q.empty() ) {
        int u = q.front(); q.pop();
        inq[u] = 0;

        for( int i = G.head[u]; i; i = G.e[i].nxt ) {
            int v = G.e[i].to;
            ll w = G.e[i].w + G.e[i].bj * C;

            if( dis[v] > dis[u] + w ) {
                dis[v] = dis[u] + w;
                lstu[v] = u, lstw[v] = G.e[i].bj;

                if( !inq[v] ) {
                    q.push( v );
                    vis[v]++;
                    inq[v] = 1;

                    //找到负环
                    if( vis[v] > n ) {
                        //多测不清空，_____x2
                        memset( vvis, 0, sizeof vvis );
                        memset( diss, 0, sizeof diss );

                        int sum = 0;
                        int _u = v;

                        //找环
                        while( 1 ) {
                            vvis[_u] = 1;
                            if( vvis[lstu[_u]] ) { sum = diss[_u] + lstw[_u] - diss[lstu[_u]]; break; }
                            diss[lstu[_u]] = diss[_u] + lstw[_u];
                            _u = lstu[_u];
                        }
                        
                        if( sum > 0 ) return 1;
                        if( sum < 0 ) return -1;
                        return 0;
                    }
                }
            }
        }
    }
    return 0;
}

//最小值
ll bs1() {
    ll l = 1, r = 1e12;
    while( l < r ) {
        ll mid = ( l + r ) >> 1;
        int re = spfa( mid );
        if( re == -1 ) r = mid - 1;
        else if( re == 1 ) l = mid + 1;
        else r = mid;
    }
    return l;
}

//最大值
ll bs2() {
    ll l = 1, r = 1e12;
    while( l < r ) {
        ll mid = ( l + r + 1 ) >> 1;
        int re = spfa( mid );
        if( re == -1 ) r = mid - 1;
        else if( re == 1 ) l = mid + 1;
        else l = mid;
    }
    return l;
}

signed main() {
    read( n, m );

    for( int i = 1; i <= m; ++i ) {
        int op, s, t, l;
        read( op, s, t, l );

        if( op == 1 ) {
            if( s > t ) G.add( t, s, -l, 1 );
            else G.add( t, s, -l, 0 );
        }
        else {
            if( s > t ) G.add( s, t, l, -1 );
            else G.add( s, t, l, 0 );
        }
    }
    for( int i = 1; i <= n; ++i ) G.add( n + 1, i, 0, 0 ); //“超级源点”的套路

    //前缀和
    for( int i = 1; i < n; ++i ) G.add( i + 1, i, -1, 0 );
    G.add( 1, n, -1, 1 );

    ll ansl = bs1(), ansr = bs2();

    //有无限多种
    if( ansr >= 1e12 ) {
        puts( "-1" );
        return 0;
    }
    printf( "%lld\n", ansr - ansl + 1 );
    return 0;
}
```

---
