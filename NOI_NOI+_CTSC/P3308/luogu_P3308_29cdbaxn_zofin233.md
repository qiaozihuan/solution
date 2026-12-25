最小割好题。

我尝试从另一个角度解释一下建图的过程，考虑求 LIS 的过程实际上是在求一个偏序集上的最长链，抽象成图就是一张 DAG 上从零入度点到零出度点的一条最长链，那么我们只需要让所有的零入度点和零出度点之间都不可达就不可能有长度大于等于原来长度的链。

考虑实现这个过程，朴素的想法是拓扑排序，但这样会有大量无用的状态，怎么减少状态？DP！考虑到 DP 的本质就是更改遍历状态空间的顺序来减少冗余状态的，所以在求 LIS 时每一个转移就是我们要连的下一个点。

然后是建图，因为一个点只能删一次所以要拆点，正常按拓扑序连边（出->入），源点向所有零入度点连边，所有零出度点向汇点连边。

最后是输出方案，这是一个经典的技巧，必定在割集中的边一定是使原图不连通的边，所以我们按照权值排序，取边删边退流即可。

最后是代码（常数太大不吸氧会 T）。

```
#include <bits/stdc++.h>

#define AC true
// #define int long long
#define dub double
#define ull unsigned long long
#define mar(x) for(int i = head[x]; i; i = e[i].nxt)
#define car(a) memset(a, 0, sizeof(a))
constexpr int inf = 1e9 + 7;
constexpr int MAXN = 710;
constexpr dub eps = 1e-5;
constexpr int mod = 998244353;
#define db if(0)
// #define local
bool ___f1___;
using namespace std;

void cmi(int &x, int y){x > y && (x = y);}
void cmx(int &x, int y){x < y && (x = y);}
#define getcha() (S==_&&(_=(S=fsr)+fread(fsr,1,1<<10,stdin),S==_)?EOF:*S++)
char fsr[1<<10],*S=fsr,*_=fsr;
inline int read( ){
    int x = 0 ; short w = 0 ; char ch = 0;
    while( !isdigit(ch) ) { w|=ch=='-';ch=getcha();}
    while( isdigit(ch) ) {x=(x<<3)+(x<<1)+(ch^48);ch=getcha();}
    return w ? -x : x;
}

namespace mxf{
    const int N = 5e5 + 10;
    struct edge{
        int u, v, f, nxt;
    } e[N << 1];
    int head[N], cur[N], cnt = 1;
    int dis[N];
    int s, t, flow, lim;
    queue<int> q;
    
    void add(int u, int v, int f){
        e[++cnt] = {u, v, f, head[u]};
        head[u] = cnt;
        e[++cnt] = {v, u, 0, head[v]};
        head[v] = cnt;
    }
    
    bool bfs( ){
        memcpy(cur, head, sizeof(int)*(lim + 1));
        memset(dis, 0, sizeof(int)*(lim + 1));
        q.push(s); dis[s] = 1;
        while(!q.empty( )){
            int x = q.front( ); q.pop( );
            mar(x){
                int y = e[i].v;
                if(dis[y] or !e[i].f) continue;
                dis[y] = dis[x] + 1;
                q.push(y);
            }
        }
        return dis[t];
    }
    
    int dfs(int x, int low){
        if(x == t){flow += low; return low;}
        int rlow = 0, used = 0;
        for(int &i = cur[x]; i; i = e[i].nxt){
            int y = e[i].v;
            if(!e[i].f or dis[y] != dis[x] + 1) continue;
            if(rlow = dfs(y, min(e[i].f, low - used))){
                e[i].f -= rlow;
                e[i^1].f += rlow;
                used += rlow;
                if(low == used) break;
            }
        } 
        return used;
    }
    
    int dinic( ){
        flow = 0;
        while(bfs( )) dfs(s, inf);
        return flow;
    }
    void pushback( ){
        for(int i = 2; i <= cnt; i += 2)
            if(e[i^1].f) e[i].f += e[i^1].f, e[i^1].f = 0;
    }
};
using namespace mxf;

struct vex{
    int x, y, z;
} val[MAXN];
struct node{int id, w;} a[MAXN];
int n;
int dp[MAXN], ed[MAXN];
void work( ){
    cnt = 1;
    n = read( );
    memset(head, 0, sizeof(int)*(n * 2 + 3));
    s = n * 2 + 1; t = n * 2 + 2;
    lim = n * 2 + 2;
    for(int i = 1; i <= n; i++) val[i].x = read( );
    for(int i = 1; i <= n; i++){
        val[i].y = read( );
        add(i, i + n, val[i].y);
        ed[i] = cnt - 1;
    }
    for(int i = 1; i <= n; i++) val[i].z = read( );
    int mxx = 0;
    for(int i = 1; i <= n; i++){
        int mx = 0;
        for(int j = 1; j < i; j++)
            if(val[j].x < val[i].x) cmx(mx, dp[j]);
        for(int j = 1; j < i; j++)
            if(val[j].x < val[i].x and dp[j] == mx)
                add(j + n, i, inf);
        dp[i] = mx + 1;
        cmx(mxx, dp[i]);
    }
    for(int i = 1; i <= n; i++){
        if(dp[i] == 1) add(s, i, inf);
        if(dp[i] == mxx) add(i + n, t, inf);
    }
    printf("%d ",dinic( ));
    for(int i = 1; i <= n; i++) a[i].id = i, a[i].w = val[i].z;
    sort(a + 1, a + n + 1, [](node x, node y){return x.w < y.w;});
    int ss = s, tt = t;
    vector<int> ans;
    for(int i = 1; i <= n; i++){
        s = a[i].id; t = a[i].id + n;
        if(!bfs( )){
            ans.push_back(a[i].id);
            e[ed[a[i].id]].f = e[ed[a[i].id] ^ 1].f = 0;
            pushback( );
            s = ss; t = tt;
            dinic( );
        }
    }
    printf("%d\n",(int)ans.size( ));
    sort(ans.begin( ), ans.end( ));
    for(int i: ans) printf("%d ",i);
    putchar('\n');
}

bool ___f2___;
signed main( ){
#ifdef local
    freopen("tes.in", "r", stdin);
    freopen("tes.out", "w", stdout);
#endif
    int T = read( ); while(T--) work( );
#ifdef local
    putchar('\n');
    printf("MLE:%lld\n",((&___f2___)-(&___f1___))/1024/1024);
    printf("TLE:%lld\n",(int)clock( ));
#endif
    return (0-0);
}
```
