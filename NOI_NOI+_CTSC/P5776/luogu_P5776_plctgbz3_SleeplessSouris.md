题意：给定一张带权无向图，求最小生成边双连通图，$n\le 12$。

题解：

考虑用 ear decomposition 的过程刻画合法条件。我们知道，一张无向图是边双连通图，等价于该图存在 ear decomposition。

因此容易想到状压 dp，以已经被耳覆盖的点集作为状态，每次扩展一个耳进行转移。直接暴力做容易做到 $\mathcal O(3^n\mathrm{poly}(n))$。

每次以一个耳为整体转移显然是不优的，不如考虑分步转移，每次扩展耳的一个点。具体而言，设 $f_{S}$ 为耳分解已经覆盖了 $S$ 中点的最小代价，$g_{S,x,y}$ 为耳分解已经覆盖了 $S$ 中点，目前正在扩展一个新的耳，当前在点 $x$，终点为 $y$ 的最小代价。

转移：

- 扩展一个形如 $x\to y\to x$ 的耳，其中 $x\in S$。这时候我们会取 $(x,y)$ 间的最小和次小边，从 $f_{S}$ 转移到 $f_{S\cup \{x\}}$。

- 开始一个形如 $x\to y\to \dots \to z$ 的耳，其中 $x,z\in S,y\notin S$。这时候应当从 $f_{S}$ 转移到 $g_{S,y,z}$。但是注意，如果 $x=z$，这种情况是错误的（已经被第一条考虑，在这里会算两次最小边），因此这时候应当转移到 $g_{S\cup\{y\},y,z}$，并在分步转移的时候限制转移点不在 $S$ 中。

- 分步转移：设目前状态为 $g_{S,x,y}$，那么我们枚举下一步走到 $z$，转移到 $g_{S\cup \{x\},z,y}$。

- 结束一个耳：从 $g_{S,x,y}$ 转移到 $f_{S\cup\{x\}}$。

最终答案即 $f_{\{1,2,\dots ,n\}}$。

时间复杂度 $\mathcal O(2^nn^3)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll INF=1e6;
ll T,n,m,dp[(1<<13)+9][14][14],f[(1<<13)+9];
ll e[14][14][2];
void solve(){
    n=read(),m=read();
    rep(i,0,n){
        rep(j,0,n)e[i][j][0]=e[i][j][1]=INF;
    }
    rep(i,1,m){
        ll x=read(),y=read(),z=read();
        if(z<e[x][y][0])e[x][y][1]=e[x][y][0],e[x][y][0]=z;
        else e[x][y][1]=min(e[x][y][1],z);
        swap(x,y);
        if(z<e[x][y][0])e[x][y][1]=e[x][y][0],e[x][y][0]=z;
        else e[x][y][1]=min(e[x][y][1],z);
    }
    /*dp[S][i][j] 表示目前已经加入了 S 中的点
    当前扩展的耳，目前走到 i，终点是 j 的最小代价*/
    rep(i,0,(1<<n)){
        rep(j,0,n){
            rep(k,0,n)dp[i][j][k]=INF;
        }
        f[i]=INF;
    }
    rep(i,1,n)f[1<<(i-1)]=0;
    rep(S,0,(1<<n)-1){
        if(f[S]<INF){
            //转移 x->y->x
            rep(x,1,n){
                if(!((S>>(x-1))&1))continue;
                rep(y,1,n){
                    if((S>>(y-1))&1)continue;
                    f[S|(1<<(y-1))]=min(f[S|(1<<(y-1))],f[S]+e[x][y][0]+e[x][y][1]);
                }
            }
            //转移 x->y->....z
            rep(x,1,n){//起点
                if(!((S>>(x-1))&1))continue;
                rep(y,1,n){//第一步
                    if((S>>(y-1))&1)continue;
                    rep(z,1,n){//终点
                        if(!((S>>(z-1))&1))continue;
                        if(x==z)dp[S|(1<<(y-1))][y][z]=min(dp[S|(1<<(y-1))][y][z],f[S]+e[x][y][0]);
                        else dp[S][y][z]=min(dp[S][y][z],f[S]+e[x][y][0]);
                    }
                }
            }
        }
        rep(x,1,n){
            rep(y,1,n){
                if(!((S>>(y-1))&1))continue;
                if(x==y)continue;
                if(dp[S][x][y]>=INF)continue;
                rep(z,1,n){
                    if((S>>(z-1))&1)continue;
                    if(x==z)continue;
                    dp[S|(1<<(x-1))][z][y]=min(dp[S|(1<<(x-1))][z][y],dp[S][x][y]+e[x][z][0]);
                }
            }
        }
        rep(x,1,n){
            if((S>>(x-1))&1)continue;
            rep(y,1,n){
                if(!((S>>(y-1))&1))continue;
                f[S|(1<<(x-1))]=min(f[S|(1<<(x-1))],dp[S][x][y]+e[x][y][0]);
            }
        }
    }
    if(f[(1<<n)-1]<INF)write(f[(1<<n)-1]),putchar('\n');
    else puts("impossible");
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    T=read();
    while(T--)solve();
    return 0;
}
```
