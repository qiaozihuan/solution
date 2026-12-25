题目链接：[P10604 BZOJ4317 Atm 的树](https://www.luogu.com.cn/problem/P10604)

这是一篇 $\mathcal O(nw \log n + n\log n( \log w+ \log n))$ 的题解。

前置知识：[点分树](https://www.luogu.com.cn/problem/P6329)，[DFS 序求 LCA](https://www.luogu.com.cn/article/pu52m9ue)（当然欧拉序也可以）

首先，求 $k$ 小值看着就不好做，套一个二分转化为求到结点 $p$ 的距离小于等于 $x$ 的点有多少个。

这就成了点分树的模板题了，不过由于不需要修改，可以不用树状数组。注意到 $w \le 10$，在每个点分树上每个结点 $p$ 开 $\mathrm{siz}_p \times w$ 的数组，枚举点分树的子树内每一个点 $u$，在 $\mathrm{dis}(p,u)$ 的位置自增；然后做前缀和即可。由于点分树高度不超过 $\log n$，这部分复杂度 $\mathcal O (nw\log n)$。查询时直接遍历所有祖先，按照点分树模板那样做就行了。由于外面套了二分，查询一个点的复杂度为 $\mathcal O( \log (wn) \log n)$。总时间复杂度就是 $\mathcal O(nw \log n + n\log n( \log w+ \log n))$，空间复杂度为 $\mathcal O (nw\log n)$。

:::info[代码]

```cpp
int n;
struct edge{
    int v,nxt,w;
}es[N*2];
int head[N],gcnt;
void add_edge(int u,int v,int w){es[++gcnt]={v,head[u],w},head[u]=gcnt;}
namespace LCA{
    int dep[N],dfn[N],ncnt,diss[N];
    int st[20][N];
    void dfs(int u,int fa){
        dep[u]=dep[fa]+1;
        dfn[u]=++ncnt;
        st[0][ncnt]=fa;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(v==fa) continue;
            diss[v]=diss[u]+es[i].w;
            dfs(v,u);
        }
    }
    bool cmp(const int x,const int y){return dep[x]<dep[y];}
    void build(){
        for(int i=1;i<=19;i++){
            for(int j=1;j+(1<<i)-1<=n;j++){
                st[i][j]=min(st[i-1][j],st[i-1][j+(1<<(i-1))],cmp);
            }
        }
    }
    int lca(int x,int y){
        if(x==y) return x;
        int l=min(dfn[x],dfn[y])+1,r=max(dfn[x],dfn[y]);
        int k=__lg(r-l+1);
        return min(st[k][l],st[k][r-(1<<k)+1],cmp);
    }
    int dis(int x,int y){
        int l=lca(x,y);
        return diss[x]+diss[y]-2*diss[l];
    }
}
namespace CT{
    using LCA::dis;
    int pre[N],siz[N];
    struct myarray{
        int nn;
        int *a;
        myarray():nn(0),a(nullptr){}
        myarray(int s):nn(s+2){a=new int[nn];memset(a,0,sizeof(int)*nn);}
        ~myarray(){delete[] a;}
        void resize(int s){nn=s+2;a=new int[nn];memset(a,0,sizeof(int)*nn);}
        const int &operator[](const int x)const{return a[x];}
        int &operator[](const int x){return a[x];}
    }t1[N],t2[N];
    void build(){
        for(int u=1;u<=n;u++)
            for(int p=u;p;p=pre[p])
                siz[p]++;
        for(int u=1;u<=n;u++){
            t1[u].resize(siz[u]*10);
            t2[u].resize(siz[u]*10);
        }
        for(int u=1;u<=n;u++){
            for(int p=u;p;p=pre[p]){
                t1[p][dis(p,u)]++;
                if(pre[p]) t2[p][dis(pre[p],u)]++;
            }
        }
        for(int u=1;u<=n;u++){
            for(int i=1;i<=siz[u]*10;i++){
                t1[u][i]+=t1[u][i-1];
                t2[u][i]+=t2[u][i-1];
            }
        }
    }
    int qry(int x,int k){
        int res=0;
        for(int p=x,l=0;p;l=p,p=pre[p]){
            int d=dis(x,p);
            if(d>k) continue;
            res+=t1[p][min(k-d,siz[p]*10)];
            if(l) res-=t2[l][min(k-d,siz[l]*10)];
        }
        return res;
    }
}
namespace CD{
    bool isrt[N];
    int siz[N],mxs[N],cen;
    void get_siz(int u,int fa){
        if(isrt[u]) return;
        siz[u]=1;
        mxs[u]=0;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(v==fa||isrt[v]) continue;
            get_siz(v,u);
            siz[u]+=siz[v];
            if(siz[v]>siz[mxs[u]]) mxs[u]=v;
        }
    }
    void get_cen(int u,int fa,int tot){
        if(isrt[u]) return;
        if(max(tot-siz[u],siz[mxs[u]])<=max(tot-siz[cen],siz[mxs[cen]]))cen=u;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(v==fa||isrt[v]) continue;
            get_cen(v,u,tot);
        }
    }
    void solve(int u){
        isrt[u]=true;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(isrt[v]) continue;
            cen=0;
            get_siz(v,u);
            get_cen(v,u,siz[v]);
            CT::pre[cen]=u;
            solve(cen);
        }
    }
}
void init(){
    LCA::dfs(1,0);
    LCA::build();
    CD::get_siz(1,0);
    CD::get_cen(1,1,n);
    CD::solve(CD::cen);
    CT::build();
}
int qry(int x,int k){
    int l=0,r=n*10,ans=0;
    while(l<=r){
        int mid=(l+r)>>1;
        int res=CT::qry(x,mid);
        if(res<=k) ans=mid,l=mid+1;
        else r=mid-1;
    }
    return ans+1;
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    int k;
    cin>>n>>k;
    for(int i=1;i<n;i++){
        int u,v,w;
        cin>>u>>v>>w;
        add_edge(u,v,w);
        add_edge(v,u,w);
    }
    init();
    for(int i=1;i<=n;i++){
        printf("%d\n",qry(i,k));
    }
    return 0;
}
```

:::
