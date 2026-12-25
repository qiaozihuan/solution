~~还是分块大佬~~

题解区都是树套树，带修莫队和聪明单 $ \log $ 做法，然而我都不会，我会分块！

先发现边权不变，所以我们的最小生成树不变，于是我们建 kruskal 重构树，就可以将操作二轻松解决，而且操作二跟操作一、三毫无关系，可以直接将操作二忽略。

根据 kruskal 重构树的性质，父亲权值大于儿子，所以对于操作三 $ x $ 能到达的点一定在重构树上构成一颗子树，可以倍增找到这颗子树的根。

用 **dfs 序**把树拍平，操作一、三就变成：

单点修改颜色

区间查询颜色种数

你发现这就是[这道题](https://www.luogu.com.cn/problem/P1903)，这道题要带修莫队，但是我太弱了只会分块！

考虑不带修怎么做，一个小 trick 就是维护上一个颜色相同的下标 $ pre_i $，若是第一个出现就令 $ pre_i = 0 $，然后我们对于区间 $ [l,r] $ 的查询就等同于查询 $ \sum_{i=l}^{r} [pre_i<l] $，这个东西权值线段树再可持久化以下就行。

然后带修的话我们可以用 set 来维护 $ pre_i $，难点在于回答答案。

对序列分块，单点修改时对块内暴力维护前缀和，查询时查询块内前缀和，若用树状数组维护复杂度为 $ n\sqrt{n}\log{n} $，且 $ \log $ 不能放进根号里，难以通过。

于是我们发现修改是 $ q $ 个单点修改，但是查询是 $ q\sqrt{n} $ 个块内查询，于是考虑 $ O(\sqrt{n}) $ 修改 $ O(1) $ 查询前缀和的数据结构，显然又能想到分块，每次维护前缀和数组，修改时等于在**前缀和数组**上区间加，用分块维护，查询即可 $ O(1) $，复杂度就变为了 $ n\sqrt{n} $。

但是可能是出题人为了卡掉除了带修莫队的其他数据结构做法，空间只有 125MB，而我们维护 $ \sqrt{n} $ 个前缀和的空间是不能接受的。

发现查询与修改块与块之间无影响，于是我们可以一次只对序列上的**一个块**考虑贡献，这样只需要维护一个前缀和，并且时间复杂度也是正确的，缺点是会跑满 $ q\sqrt{n} $，常数较大。

代码如下:
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N=3e5+10;
int n,m,q,cnt,num,c[N],que[N][7];
struct edge{int u,v,w;}E[N];
struct FaC{
    int fa[N];
    void init(){for(int i=1;i<N;i++) fa[i]=i;}
    int find(int x){return (fa[x]==x?x:fa[x]=find(fa[x]));}
    int merge(int x,int y){
        int fx=find(x),fy=find(y);
        if(fx==fy) return 0;
        fa[fy]=fx;
        return 1;
    }
}F;
void read(){
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=1;i<=m;i++){
        cin>>E[i].u>>E[i].v>>E[i].w;
    }
    for(int i=1;i<=q;i++){
        cin>>que[i][0]>>que[i][1]>>que[i][2];
    }
    map<int,int> mp;
    for(int i=1;i<=n;i++){
        int &id=c[i];
        if(!mp[id]) mp[id]=++num;
        id=mp[id];
    }
    for(int i=1;i<=q;i++)if(que[i][0]==1){
        int &id=que[i][2];
        if(!mp[id]) mp[id]=++num;
        id=mp[id];
    }
}
bool cmp(edge a,edge b){return a.w<b.w;}
int fto[N],W[N];
int tot,dfn[N],sz[N],dep[N],f[N][21];
vector<int> G[N];
void add_edge(int u,int v){G[u].push_back(v);}
void init_dfs(int x){
    dfn[x]=++tot; sz[x]=1;
    for(int i=1;i<=20;i++) f[x][i]=f[f[x][i-1]][i-1];
    for(int y:G[x]){
        dep[y]=dep[x]+1;
        f[y][0]=x;
        init_dfs(y);
        sz[x]+=sz[y];
    }
}
int lca(int x,int y){
    if(dep[x]<dep[y]) swap(x,y);
    for(int i=20;i>=0;i--) if(dep[f[x][i]]>=dep[y]) x=f[x][i];
    if(x==y) return x;
    for(int i=20;i>=0;i--) if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];
    return f[x][0];
}
int get(int x,int w){
    for(int i=20;i>=0;i--) if(f[x][i]!=0 && W[f[x][i]]<=w){
        x=f[x][i];
    }
    return x;
}
void build_kruskal_Tree(){
    cnt=n;
    F.init();
    for(int i=1;i<=n;i++) fto[i]=i;
    sort(E+1,E+1+m,cmp);
    for(int i=1;i<=m;i++){
        int fu=F.find(E[i].u),fv=F.find(E[i].v);
        if(F.merge(fu,fv)){
            ++cnt;
            add_edge(cnt,fto[fu]);
            add_edge(cnt,fto[fv]);
            W[cnt]=E[i].w;
            fto[fu]=fto[fv]=cnt;
        }
    }
    init_dfs(cnt);
}
set<int> s1[N],s2[N];
int inf,A[N],nxt[N],pre[N],ans[N],tmpnxt[N];
void init_color(){
    inf=cnt+1;
    for(int i=1;i<=cnt;i++) A[dfn[i]]=c[i];
    for(int i=1;i<=num;i++){
        s1[i].insert(inf);
        s2[i].insert(inf);
    }
    for(int i=1;i<=cnt;i++){
        if(A[i]){
            nxt[i]=-*s2[A[i]].upper_bound(-i);
            if(nxt[i]==-inf) nxt[i]=0;
            else pre[nxt[i]]=i;
            s1[A[i]].insert(i);
            s2[A[i]].insert(-i);
        }else nxt[i]=inf;
    }
    for(int i=1;i<=cnt;i++) tmpnxt[i]=nxt[i];
}
void init_upd(int x,int c,int id){
    int p,n;
    p=*s1[A[x]].upper_bound(x);
    n=-*s2[A[x]].upper_bound(-x);
    if(p!=inf){
        if(n==-inf) nxt[p]=0;
        else nxt[p]=n;
        que[id][1]=p; que[id][2]=nxt[p];
    }
    s1[A[x]].erase(x); s2[A[x]].erase(-x);
    A[x]=c;
    p=*s1[c].upper_bound(x);
    n=-*s2[c].upper_bound(-x);
    if(n==-inf) nxt[x]=0;
    else nxt[x]=n;
    que[id][3]=x; que[id][4]=nxt[x];

    if(p!=inf){
        nxt[p]=x;
        que[id][5]=p; que[id][6]=nxt[p];
    }
    s1[c].insert(x); s2[c].insert(-x);
}
int B,l[N],r[N],bel[N];
int numB,S[N],lazy[N];
void init_query(){
    for(int i=1;i<=q;i++){
        int o=que[i][0],x=que[i][1],y=que[i][2];
        if(o==1){
            que[i][1]=que[i][2]=0;
            init_upd(dfn[x],y,i);
        }
        if(o==2){
            ans[i]=W[lca(x,y)];
        }
        if(o==3){
            int f=get(x,y);
            que[i][1]=dfn[f]; que[i][2]=dfn[f]+sz[f]-1;
        }
    }
}
void init_fk(){
    B=500;
    for(int i=0;i<=inf;i++) bel[i]=i/B+1;
    for(int i=0;i<=inf;i++) r[bel[i]]=i;
    for(int i=inf;i>=0;i--) l[bel[i]]=i;
    numB=bel[inf];
}
void add(int x,int w){
    int p=bel[x];
    for(;x<=r[p];x++) S[x]+=w;
    p++;
    for(;p<=numB;p++) lazy[p]+=w;
}
void upd(int x,int w){
    add(nxt[x],-1);
    nxt[x]=w;
    add(nxt[x],1);
}
int query(int x){
    return S[x]+lazy[bel[x]];
}
void work(){
    for(int i=1;i<=numB;i++){
        for(int j=0;j<=inf;j++) S[j]=lazy[j]=0;
        int L=l[i],R=r[i];
        if(L==0) L=1;
        if(R==inf) R=cnt;
        if(L>R) continue;
        for(int j=L;j<=R;j++) nxt[j]=tmpnxt[j];
        for(int j=L;j<=R;j++) add(tmpnxt[j],1);
        for(int j=1;j<=q;j++){
            if(que[j][0]==1){
                if(L<=que[j][1] && que[j][1]<=R) upd(que[j][1],que[j][2]);
                if(L<=que[j][3] && que[j][3]<=R) upd(que[j][3],que[j][4]);
                if(L<=que[j][5] && que[j][5]<=R) upd(que[j][5],que[j][6]);
            }
            if(que[j][0]==3){
                int ql=max(L,que[j][1]),qr=min(R,que[j][2]);
                if(ql<=qr){
                    if(ql==L && qr==R) ans[j]+=query(que[j][1]-1);
                    else{
                        for(int k=ql;k<=qr;k++){
                            if(nxt[k]<que[j][1]) ans[j]++;
                        }
                    }
                }
            }
        }
    }
}
void out(){
    for(int i=1;i<=q;i++) if(que[i][0]>1){
        cout<<ans[i]<<'\n';
    }
}
int main(){
    ios::sync_with_stdio(false);
    std::cin.tie(0);
    std::cout.tie(0);
    freopen("nzq.in","r",stdin);
    freopen("nzq.out","w",stdout);
    read();
    build_kruskal_Tree();
    init_color();
    init_query();
    init_fk();
    work();
    out();
    cerr<<1.0*clock()/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
