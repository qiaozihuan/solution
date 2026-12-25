## 题意

> 给定两棵 $n$ 个点的树 $p,q$，树上点的编号均为 $1\sim n$ 且有共用点权。$m$ 次操作，每次给定 $u,v,k$，对于在 $p$ 树上位于 $u\to v$ 路径上的点，将它的点权加上 $k$；操作完之后询问 $u,v$ 在 $q$ 树上的路径上的点的点权和，答案对 $2^{64}$ 取模。
>
> $n,Q\le 2\times 10^5$，6s。

## 解法

考虑对操作分块 + 重构。取阈值 $B$，每连续 $B$ 个操作为一块，解决完一个块的操作后将修改更新到原树上，那么一次询问就可以拆成 $u,v$ 在静态的 $q$ 树上的路径和，以及本块内已执行的操作对 $u,v$ 路径和的增量。前者可以通过预处理每个点在 $q$ 树上的根链点权和、求出 $\operatorname{lca}(u,v)$ 后树上差分，后者考虑枚举同一块内已执行的操作 $(u',v',k)$，我们需要求出 $p$ 树上 $u'\to v'$ 和 $q$ 树上 $u\to v$ 两条路径的点集交的大小，再乘上 $k$ 就得到了 $(u',v',k)$ 的贡献。

为了方便同样将操作 $(u',v',k)$ 和询问 $(u,v)$ 进行类似的树上差分，那么问题转化成：$(u',k)$ 的操作是在 $p$ 树上将 $p$ 的所有祖先的点权加 $k$，询问是求 $u$ 在 $q$ 树上的根链和。考虑对 $q$ 树进行树分块，取阈值 $C$，在 $q$ 树上选 $O(n/C)$ 个关键点，使得对于每个点 $u$ 它和最近的关键点祖先的距离是 $O(C)$。给关键点编号，对于 $i$ 号关键点 $id_i$，考虑求出 $f(i,u)$ 表示 $q$ 树上 $id_i$ 的根链与 $p$ 树上 $u$ 的根链的交集大小。设 $u$ 的最近关键点祖先的编号为 $bel_u$，那么两条根链的交集大小就可以拆成 $f(bel_u,u')$ 加上 $q$ 树上 $u\to id_{bel_u}$（不含 $id_{bel_u}$）这段路径与 $u'$ 在 $p$ 树的根链的交集大小。

对于后一部分贡献，注意到树分块后 $q$ 树上这部分路径长度只有 $O(C)$，考虑枚举这 $O(C)$ 个点，那问题就变成：给 $p$ 树的若干条根链加权值 $k$，求一个点的权值，转化一下变成单点加、求子树和。由于前面加权值的操作只会进行 $O(Q)$ 次，而查询总次数是 $O(QB)$ 的，所以考虑分块维护、根号平衡。把问题放到 dfs 序上变成单点加区间和，差分一下变成后缀加单点询问，然后取块长 $D$，对 dfs 序分块，维护整块的整体加标记，后缀加拆成若干整块加和若干次散点加即可。

最后重构的时候，仍然树上差分，然后在节点上打标记来描述路径加、最后 dfs 一遍即可获得最新的点权，重构的复杂度就是 $O(n)$。

这样总复杂度就是：
$$
\mathcal O\left(n\frac{n}{C}+n\frac{Q}{B}+Q\left(B+C+D+\frac nD\right)\right)
$$
反正 $n,Q$ 同阶直接全取 $B=C=D=\sqrt n$ 就有总复杂度是 $O(n\sqrt n)$。由于 $f$ 是 $O(n\sqrt n)$ 大小的，可能会出现开大了 MLE 开小了 TLE 的情况；而 $f$ 又不受操作影响，所以把操作离线，最近关键点祖先相同的询问放一起处理，这样 $f$ 就可以降到 $O(n)$ 的大小，常数也有显著降低。

```cpp
// #pragma GCC target("avx2,bmi,bmi2,lzcnt,popcnt")
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;typedef unsigned long long ull;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}

/*
省略快读快写
*/

const int maxn=2e5+5,B=280,maxb=maxn/B+5,C=345,maxc=maxn/C+5,D=450,maxd=maxn/D+5;
int n,Q,m,f[maxn],id[maxc],ccnt;ull a[maxn],abv[maxn];
int lg[maxn];struct Tree{
    struct Edge{int to,nxt;}e[maxn<<1];int head[maxn],ecnt;
    inline void addEdge(int u,int v){e[++ecnt]=Edge{v,head[u]},head[u]=ecnt;}
    int anc[20][maxn],pa[maxn],dfn[maxn],rnk[maxn],siz[maxn],lim[maxn],clo;
    inline int get(int u,int v){return dfn[u]<dfn[v]?u:v;}
    void dfs0(int u,int fa){
        pa[u]=fa,anc[0][dfn[u]=++clo]=fa,siz[u]=1,rnk[clo]=u;
        for(int i=head[u],v;i;i=e[i].nxt)if((v=e[i].to)!=fa)dfs0(v,u),siz[u]+=siz[v];
        lim[u]=dfn[u]+siz[u]-1;
    }inline void init(){
        for(int j=1;j<=18;j++)for(int i=1;i+(1<<j)-1<=n;i++)anc[j][i]=get(anc[j-1][i],anc[j-1][i+(1<<j-1)]);
    }inline int lca(int u,int v){if(u==v)return u;if((u=dfn[u])>(v=dfn[v]))swap(u,v);int t=lg[v-u++];return get(anc[t][u],anc[t][v-(1<<t)+1]);}
}p,q;struct Query{int u,v,g;ull val;}rec[maxn];int belq[maxn],lft[maxb],bel[maxn];ull b[maxn],sum[maxd];
int h[maxn];ull ans[maxn];pair<int,int>apl[maxn*3];int acnt,mq;
inline void dfs1(){
    for(int o=n,u,fa;o;o--){
        u=q.rnk[o],fa=q.pa[u];
        if(!fa||h[u]>=C)id[bel[u]=++ccnt]=u,h[u]=0;
        chkmax(h[fa],h[u]+1);
    }
}inline void dfs(){
    for(int o=1,u;o<=n;o++){
        u=q.rnk[o];
        if(!bel[u])bel[u]=bel[q.pa[u]];
    }
}inline void add(int i,ull k){
    int cur=(i-1)/D+1;for(int lim=h[cur],j=i;j<=lim;j++)b[j]+=k;
    for(i=cur+1;i<=m;i++)sum[i]+=k;
}inline ull ask(int i){return b[i]+sum[(i-1)/D+1];}
inline void calc(int qid,int u,int coe){
    ull res=abv[u];int c=bel[u],tg=q.dfn[id[c]];
    acnt++,apl[acnt]=mk(c,qid<<1|coe);
    for(int i=lft[belq[qid]],g;i<=qid;i++){
        g=rec[i].g,res+=(q.dfn[g]<=tg&&tg<q.lim[g]?rec[i].val:0ull);
    }for(;u!=id[c];u=q.pa[u])res+=ask(p.lim[u])-ask(p.dfn[u]-1);
    coe?(ans[qid]-=res<<1):(ans[qid]+=res);
}inline void dfs2(){
    for(int o=n,u;o;o--){
        u=p.rnk[o];
        abv[p.pa[u]]+=abv[u],a[u]+=abv[u];
    }
}inline void dfs3(){
    for(int o=1,u;o<=n;o++){
        u=q.rnk[o];
        abv[u]=a[u]+abv[q.pa[u]];
    }
}inline void solve(int aL,int aR,int c){
    int cur=q.dfn[id[c]];
    memset(f,0,sizeof(f));for(int o=1,u,fa;o<=n;o++){
        u=p.rnk[o],fa=p.pa[u];
        f[u]=f[fa]+(q.dfn[u]<=cur&&cur<q.lim[u]);
    }int tg=q.dfn[id[c]];for(int _=aL;_<aR;_++){
        int qid=apl[_].second>>1,coe=apl[_].second&1;ull res=0;
        for(int i=lft[belq[qid]];i<=qid;i++){
            res+=rec[i].val*(f[rec[i].u]+f[rec[i].v]-(f[rec[i].g]<<1));
        }coe?(ans[qid]-=res<<1):(ans[qid]+=res);
    }
}
bool MemoryED;int main(){
    read(n,Q);for(int i=1;i<=n;i++)read(a[i]);
    for(int i=2,u,v;i<=n;i++)lg[i]=lg[i>>1]+1,read(u,v),p.addEdge(u,v),p.addEdge(v,u);
    for(int i=1,u,v;i<n;i++)read(u,v),q.addEdge(u,v),q.addEdge(v,u);
    p.dfs0(1,0),q.dfs0(1,0),p.init(),q.init();
    dfs1(),dfs(),dfs3();for(int i=1;i<=n;i+=D)h[++m]=i+D-1;h[m]=n;
    ull k;lft[mq=1]=1;for(int _=1,u,v,g1,g2,cnt=0;_<=Q;_++){
        read(u,v,k),g1=p.lca(u,v),g2=q.lca(u,v),rec[_]=Query{u,v,g1,k},cnt++,belq[_]=mq;
        add(p.dfn[u],k),add(p.dfn[v],k),add(p.dfn[g1],-k);if(g1>1)add(p.dfn[p.pa[g1]],-k);
        calc(_,u,0),calc(_,v,0),calc(_,g2,1);ans[_]+=ask(p.lim[g2])-ask(p.dfn[g2]-1)+a[g2];
        if(cnt>=B){
            memset(abv,0,sizeof(abv)),memset(b,0,sizeof(b)),memset(sum,0,sizeof(sum));
            for(int i=lft[mq];i<=_;i++){
                abv[rec[i].u]+=rec[i].val,abv[rec[i].v]+=rec[i].val,abv[rec[i].g]-=rec[i].val;
                if(rec[i].g>1)abv[p.pa[rec[i].g]]-=rec[i].val;
            }dfs2(),dfs3(),cnt=0,lft[++mq]=_+1;
        }
    }sort(apl+1,apl+acnt+1);for(int l=1,r=1;l<=acnt;l=r){
        int c=apl[l].first;for(;r<=acnt&&apl[r].first==c;r++);
        solve(l,r,c);
    }for(int i=1;i<=Q;i++)write(ans[i],'\n');
    return 0;
}
```
