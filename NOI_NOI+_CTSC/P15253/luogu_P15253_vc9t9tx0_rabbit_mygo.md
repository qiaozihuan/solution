定义 $g(S)$ 表示数集 $S$ 中所有元素的和。先考虑如何求出数集 $f(S) = \{T \subseteq S | g(T)\}$ 的 $mex$。

考虑从小到大考虑 $S$ 中的元素。记 $r$ 表示当前 $f(S) = \{x | 0 \leq x \leq r\}$。假设现在考虑到元素 $v$，若 $v \leq r+1$，则就将 $r$ 加上 $v$ 即可；否则 $f(S)$ 的 $mex$ 就是 $r+1$。  

对于查询 $(x,y)$，我们希望路径 $(x,y)$ 上的点越多越好。先考虑 $x,y$ 之间只构成简单环的情况，我们可以从 $x$ 走到 $y$，再从 $y$ 走回 $x$，最后从 $x$ 走到 $y$，结果是环上的所有点都可以取到；考虑 $x,y$ 在一个边双里的情况，我们可以先提取一个包含 $x,y$ 的简单环，剩下未被走到的点就随便走，反正最后都会回到初始的环上。

所以我们得到结论：对于在同一个边双内的两点 $(x,y)$，总存在一种边定向方案，使得存在一个 $x$ 到 $y$ 的路径覆盖了边双内的所有点。

那么缩点，$(x,y)$ 的极大路径就是缩点后树上对应路径。  

对单个询问，考虑以下做法。对于值域上界 $r$，我们显然先将集合中所有小于等于 $r+1$ 的数贪心加入；记新的值域上界为 $r'$，若 $[r+1,r'+1]$ 之间没有值，则 $mex$ 就为 $r'+1$，否则得到 $r''$ 相较 $r$ 至少翻倍。所以这种“跳跃”过程至多有 $O(\log V)$ 次，其中 $V$ 是集合元素最大值。  

对多个询问，考虑统一进行上述做法。对每个点做向根节点前缀和 $s$，则树上路径 $(x,y)$ 的信息为 $s_x+s_y-s_{lca_{x,y}}-s_{fa_{lca_{x,y}}}$；我们从小到大枚举点权 $v$，每次先将点权等于 $v$ 都在树上做子树加；然后处理 $r+1=v$ 的询问，并且将其挂在 $r'+1$ 处。  

时间复杂度 $O(n \log n \log V)$。  

```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#include <vector>
#include <map>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define GO(x) for(int i = h[x],y = e[i];i;y = e[i=ne[i]])
#define ve std::vector
#define pb push_back
#define ll long long
#define up std::map
static char stkk[200];
template<typename T>inline void output(T x){
    if(!x)return putchar('0'),void();
    if(x<0)x = ~x+1,putchar('-');
    int top = 0;
    for(;x;stkk[++top]=x%10^48,x/=10);
    for(;top;putchar(stkk[top--]));
}
template<typename T>inline void readx(T &x){
    x = 0;int y = 1;char c = getchar();
    for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
    for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
    x *= y;
}
const int N = 1e6+10,M = 2e6+10,nf = 1e9+10;
struct node{
    int x,y;
}te[M];
static int e[M<<1],ne[M<<1],h[N],tot;
inline void add(int x,int y){
    e[++tot] = y,ne[tot] = h[x],h[x] = tot;
}
static int dfn[N],low[N],dfsct,stk[N],stp,sc[N],idct;
static bool vis[N];
inline void ckmin(int &x,int y){
    x>y&&(x=y);
}
void dfs0(int x,int fr){
    dfn[x] = low[x] = ++dfsct;
    stk[++stp] = x;
    GO(x)if(y^fr){
        if(!dfn[y])dfs0(y,x),ckmin(low[x],low[y]);
        else if(!vis[y])ckmin(low[x],dfn[y]);
    }
    if(dfn[x]==low[x]){
        ++idct;
        for(int y = stk[stp];stp&&y!=x;y = stk[--stp])vis[y] = 1,sc[y] = idct;
        if(!stp||stk[stp]!=x)puts("err"),exit(0);
        sc[stk[stp--]] = idct;vis[x] = 1;
    }
}
static int sn[N],sz[N],dep[N],fa[N],top[N];
void dfs1(int x,int fr){
    dep[x] = dep[fa[x]=fr]+(sz[x]=1);
    dfn[x] = ++dfsct;
    GO(x)if(y^fr){
        dfs1(y,x),sz[x]+=sz[y];
        if(sz[sn[x]]<sz[y])sn[x] = y;
    }
}
void dfs2(int x,int tt){
    if(!x)return;
    top[x] = tt;
    dfs2(sn[x],tt);
    GO(x)if(y^fa[x]&&y^sn[x])dfs2(y,y);
}
inline int lca(int x,int y){
    for(;top[x]!=top[y];x = fa[top[x]])if(dep[top[x]]<dep[top[y]])std::swap(x,y);
    return dep[x]<dep[y]?x:y;
}
static int n,m,q,sid,x[N],y[N],z[N];
static ll ans[N];
struct D0{
    ll tr[N];
    void my(int x,int d){
        for(;x<=dfsct;tr[x]+=d,x+=x&-x);
    }
    void my(int l,int r,int d){
        my(l,d),my(r+1,-d);
    }
    ll qy(int x){
        ll ans = 0;for(;x;ans+=tr[x],x&=x-1);return ans;
    }
}t0;
inline ll get(int x){
    return x?t0.qy(dfn[x]):0;
}
inline void qy(int i){
    ans[i] = get(x[i])+get(y[i])-get(z[i])-get(fa[z[i]]);
}
inline void my(int x,int d){
    t0.my(dfn[x],dfn[x]+sz[x]-1,d);
}
static ve<int> f[N],g[N];
static int w[N],xx[N],tp;
static up<int,up<int,bool>> use;
signed main(){
    //file
    //rd
    readx(n),readx(m),readx(sid);
    FOR(i,1,n)readx(w[i]),xx[++tp] = w[i];
    xx[++tp] = nf;
    std::sort(xx+1,xx+1+tp);tp = std::unique(xx+1,xx+1+tp)-xx-1;
    FOR(i,1,n)g[std::lower_bound(xx+1,xx+1+tp,w[i])-xx].pb(i);
    int tx,ty;
    FOR(i,1,m){
        readx(tx),readx(ty);
        add(tx,ty),add(ty,tx);
        te[i].x = tx,te[i].y = ty;
    }
    readx(q);
    FOR(i,1,q)readx(x[i]),readx(y[i]);
    //dfs0
    dfs0(1,0);
    //rebd,dfs1,dfs2
    FOR(i,1,n)h[i] = 0;tot = 0;
    FOR(i,1,m){
        int x = sc[te[i].x],y = sc[te[i].y];
        if(x==y)continue;
        if(x>y)std::swap(x,y);
        bool &t = use[x][y];
        if(!t){
            t = 1;
            add(x,y),add(y,x);
        }
    }
    dfsct = 0;dfs1(1,0),dfs2(1,1);
    //get x,y,z,init f
    int p = std::upper_bound(xx+1,xx+1+tp,1)-xx-1;
    // printf("p:%d\n",p);
    // exit(0);
    FOR(i,1,q){
        z[i] = lca(x[i]=sc[x[i]],y[i]=sc[y[i]]);
        f[p].pb(i);
    }
    //saomiaoxian
    FOR(i,1,tp+1){
        int v = xx[i];
        for(auto &t:g[i])my(sc[t],v);
        for(auto &t:f[i]){
            qy(t);
            if(ans[t]+1>v&&i!=tp+1){
                if(ans[t]+1>=nf)f[tp+1].pb(t);
                else{
                    int pos = std::upper_bound(xx+1,xx+1+tp,ans[t]+1)-xx-1;
                    if(pos>i)f[pos].pb(t);
                }
            }
        }
    }
    //output
    FOR(i,1,q)output(ans[i]+1),putchar(10);
    return 0;
}
```
