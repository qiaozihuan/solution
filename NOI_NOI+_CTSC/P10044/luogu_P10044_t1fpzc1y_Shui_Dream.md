观察到这个问题如果没有特殊性质，是很难做的。考虑最简单的暴力做法。枚举环上出现的边 $u\xrightarrow{w} v$。我们把 $v$ 当作起点，初始距离是 $w$，终点是 $u$。跑一点 Dij 求最短路。复杂度可以做到 $O(m^2\log m)$。

考虑优化这个算法。注意到环上的点必然在同一个强连通分量里面里，因此先缩强连通。观察到性质 $m-n$ 比较小，且原图弱连通。设这个分量的点数为 $k$。那么由于原图弱联通，不在这个分量内的边至少有 $n-k$ 条，因此这个强连通分量内的边至多有 $m-(n-k)=m-n+k$ 条。

现在问题变成对于一个强连通图找最小环，先随便拿一个点建深度搜索树，这是一个外向树，所以必然经过非环边。我们可以枚举非环边跑 Dij。复杂度变成了 $O(m(m-n)\log m)$ 还是不能通过。考虑我们跑最短路时只保留有非环边的点，称这些点为特殊点，总数是 $O(m-n)$ 级别。特殊点之间若可以不经过其他特殊点到达，要么经过非环边，要么经过树上的边，树上的点是固定的。考虑线段树优化 Dij。每次轮到点 $u$ 拓展时，把 $w-dep_u$ 转移到子树区间。每次相当于找一个 $dep_u+w$ 最小的点拓展，线段树可以维护。复杂度做到 $O(n+(m-n)^2\log (m-n))$。有点卡常。

代码有一点长，但是没啥细节。

```cpp
#include<bits/stdc++.h>
#define pli pair<LL,int>
#define fi first
#define nd second
#define lc(p) p<<1
#define rc(p) p<<1|1
#define psb push_back
using namespace std;
typedef long long LL;
inline int read(){
    char ch=getchar();
    while(!isdigit(ch) && ch!='-') ch=getchar();
    int x=0,ff=1; if(ch=='-') ff=-1,ch=getchar();
    while(isdigit(ch)) x=(x<<3) + (x<<1) + (ch^48),ch=getchar();
    return x*ff;
}
const int N=3e5+5; const LL inf=1e16;
int n,m,dfn[N],low[N],st[N],tp,tot,col[N],gn,vc[N],ld[N],rd[N]; vector< pair<int,int> > e[N],e2[N],e3[N];
bool vis[N],bj[N]; LL lw[N],fd[N],ans=inf;
void tarjan(int u){
    dfn[u]=low[u]=++tot; st[++tp]=u; vis[u]=1;
    for(auto [v,w]:e[u]){
        if(!dfn[v]) tarjan(v),low[u]=min(low[u],low[v]);
        else if(vis[v]) low[u]=min(low[u],dfn[v]);
    }
    if(low[u]==dfn[u]){
        vc[++gn]=u;
        while(1){
            vis[st[tp]]=0; col[st[tp]]=u;
            if(st[tp--]==u) break;
        }
    }
}
void dfs1(int u){
    vis[u]=1;
    for(auto [v,w]:e[u]) if(col[v]==col[u]){
        if(!vis[v] ) { e2[u].psb({v,w}); dfs1(v);}
        else e3[u].psb({v,w}),bj[u]=bj[v]=1;
    }
}
void dfs2(int u){
    if(bj[u]) st[ld[u]=++tp]=u;
    for(auto [v,w]:e2[u]){ lw[v]=lw[u]+w; dfs2(v);}
    if(bj[u]) rd[u]=tp;
}
struct node{
    pli ma,mb; LL tg;
} tr[N<<2];
void pushup(int p){
    tr[p].mb=min(tr[lc(p)].mb,tr[rc(p)].mb);
    tr[p].ma=min({tr[lc(p)].ma,tr[rc(p)].ma,{tr[p].mb.fi+tr[p].tg,tr[p].mb.nd}});
}
void build(int p,int L,int R){
    tr[p].tg=inf; if(L==R) {
        int u=st[L];  tr[p].ma={inf,u}; tr[p].mb={lw[u],u}; tr[p].tg=inf;
        return ;
    } int mid=(L+R)/2; build(lc(p),L,mid); build(rc(p),mid+1,R); pushup(p);
}
void Mdf(int p,int L,int R,int lt,int rt,LL w){
    if(tr[p].mb.fi==inf) return ;
    if(L>=lt && R<=rt){
        if(w<tr[p].tg){
            tr[p].tg=w;
            if(L==R) tr[p].ma.fi=min(inf,w+tr[p].mb.fi);
            else pushup(p);
        }
        return ;
    } int mid=(L+R)/2;
    if(lt<=mid) Mdf(lc(p),L,mid,lt,rt,w);
    if(rt>mid) Mdf(rc(p),mid+1,R,lt,rt,w);
    pushup(p);
}
void Mban(int p,int L,int R,int kx){
    if(L==R) { tr[p].tg=tr[p].ma.fi=tr[p].mb.fi=inf; return ;}
    int mid=(L+R)/2;
    if(kx<=mid) Mban(lc(p),L,mid,kx);
    else Mban(rc(p),mid+1,R,kx);
    pushup(p);
}
void Dij(int T,int S,int w0){
    for(int i=1;i<=tp;i++) fd[st[i]]=inf;
    build(1,1,tp); Mdf(1,1,tp,ld[S],ld[S],w0-lw[S]);
    while(1){
        int u=tr[1].ma.nd; fd[u]=tr[1].ma.fi; if(u==T) break;
        Mban(1,1,tp,ld[u]); Mdf(1,1,tp,ld[u],rd[u],fd[u]-lw[u]);
        for(auto [v,w]:e3[u]) if(fd[v]==inf) Mdf(1,1,tp,ld[v],ld[v],fd[u]+w-lw[v]);
    }
    ans=min(ans,fd[T]);
}
int main(){
    n=read(); m=read();
    for(int i=1;i<=m;i++){
        int u=read(),v=read(),w=read();
        e[u].psb({v,w});
    }
    for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i);
    memset(vis,0,sizeof(vis));
    for(int ii=1;ii<=gn;ii++){
        tp=0; int su=vc[ii];
        dfs1(su); dfs2(su); 
        for(int i=1;i<=tp;i++){
            int u=st[i]; 
            for(auto [v,w]:e3[u]) Dij(u,v,w);
        }
    } printf("%lld",(ans<inf)?ans:-1);
    return 0;
}
```
