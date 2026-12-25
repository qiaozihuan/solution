## Solution
不需要虚树的 $O(n^{\frac{5}{3}})$ 简单做法。  



首先 $f(x,y)$ 就是 $x$ 到 $y$ 所有简单路径上最大边权的最小值，放在 kruskal 重构树上就是 $f(x,y)=w_{LCA(x,y)}$。那么问题就转化为了在一棵二叉树上求 $\sum\limits_{l\le x<y\le r}w_{LCA(x,y)}$，这个形式比较难以维护，所以考虑分块。  


每 $B$ 个数一个块，那么答案就分为了几个部分：整块内部贡献，整块对区间内其他数的贡献，散块间的贡献。  


对于整块内部，用 ST 表+欧拉序 实现 $O(1)$ 查询 LCA，就可以 $O(\frac{n}{B}\times B^2)=O(nB)$ 暴力预处理所有整块内部贡献。  


对于整块对其他数的贡献，考虑对每个块，预处理出每个数 $i$ 对其贡献，即 $\sum\limits_{x\in block} w_{LCA(i,x)}$。先 dfs 一遍处理出重构树上每个子树 $u$ 内有多少个点在此块中，记为 $c_u$，再 dfs 一遍计算贡献。具体地，对于每个非叶子节点 $u$，考虑其何时作为 LCA 出现在所求贡献中，显然是一个非块内数与一个块内数分别在其左右儿子内时出现。那么利用所求 $c_u$，dfs 递归处理即可，详见代码。这部分是 $O(\frac{n^2}{B})$ 的。    


对于散块，每次询问直接 $O(B^2)$ 暴力计算相互贡献。  


最后考虑复杂度，设 $n,q$ 同阶，则总复杂度为 $O(\frac{n^2}{B}+nB^2)$，取 $B=n^{\frac{1}{3}}$ 得时间复杂度 $O(n^{\frac{5}{3}})$。   



空间复杂度 $O(\frac{n^2}{B})$，可调整块长来防卡空间，虽然这题没卡。

## Code
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace io{快读}using namespace io;
const int N=1e5+5,N2=N/2,B=50,NB=N2/B+5,lgN=__lg(N*2)+5;
int n,m,q,tot,nb,fa[N],T[N][2],h[N],L[NB],R[NB],bel[N];
tuple<int,int,int>E[N*2];
int find(int u){return u==fa[u]?u:fa[u]=find(fa[u]);}
void merge(int u,int v,int p){
    int fu=find(u),fv=find(v);
    if(fu==fv)return;
    fa[fu]=fa[fv]=++tot;
    h[tot]=p;fa[tot]=tot;
    T[tot][0]=fu;T[tot][1]=fv;
}
void kru(){
    sort(E+1,E+m+1);tot=n;
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<=m;i++){
        auto [p,u,v]=E[i];
        int fu=find(u),fv=find(v);
        if(fu==fv)continue;
        merge(u,v,p);
    }
}
int cnt,lgn,dfn[N*2],pos[N*2],to[N*2],mn[N*2][lgN];
void dfs1(int u){
    dfn[++cnt]=u;mn[cnt][0]=cnt;
    pos[u]=cnt;to[cnt]=u;
    if(u<=n)return;
    for(int v:T[u]){
        dfs1(v);
        dfn[++cnt]=u;
        mn[cnt][0]=pos[u];
    }
}
int LCA(int u,int v){
    int l=min(pos[u],pos[v]),r=max(pos[u],pos[v]),len=__lg(r-l+1);
    return to[min(mn[l][len],mn[r-(1<<len)+1][len])];
}
int now,c[N];
#define ll long long 
ll fb[NB][N2],res[NB];
void dfs2(int u){
    if(u<=n){
        if(bel[u]==now)c[u]=1;
        return;
    }
    for(int v:T[u]){
        dfs2(v);
        c[u]+=c[v];
    }
}
void dfs3(int u,ll tg){
    if(u<=n){
        fb[now][u]=tg;
        return;
    }
    dfs3(T[u][0],tg+1ll*c[T[u][1]]*h[u]);
    dfs3(T[u][1],tg+1ll*c[T[u][0]]*h[u]);
}
ll fk(int l,int r){
    ll ans=0;
    for(int i=l;i<=r;i++)
        for(int j=i+1;j<=r;j++)
            ans+=h[LCA(i,j)];
    return ans;
}
ll ask(int l,int r){
    if(bel[l]==bel[r])return fk(l,r);
    ll ans=fk(l,R[bel[l]])+fk(L[bel[r]],r);
    for(int i=bel[l]+1;i<bel[r];i++)
        ans+=fb[i][r]-fb[i][R[i]]+fb[i][R[bel[l]]]-fb[i][l-1]+res[i];
    for(int i=l;i<=R[bel[l]];i++)
        for(int j=L[bel[r]];j<=r;j++)
            ans+=h[LCA(i,j)];
    return ans;
}
int main(){
    read(n,m);
    for(int i=1,u,v,w;i<=m;i++){
        read(u,v,w);
        E[i]={w,u,v};
    }kru();dfs1(tot);
    int lgn=__lg(cnt);
    for(int j=1;j<=lgn;j++)
        for(int i=1;i+(1<<j)-1<=cnt;i++)
            mn[i][j]=min(mn[i][j-1],mn[i+(1<<(j-1))][j-1]);
    fill(L,L+NB,1e9);
    for(int i=1;i<=n;i++){
        bel[i]=(i-1)/B+1;
        nb=max(nb,bel[i]);
        L[bel[i]]=min(L[bel[i]],i);
        R[bel[i]]=i;
    }
    for(now=1;now<=nb;now++){
        fill(c,c+tot+1,0);
        dfs2(tot);dfs3(tot,0);
        for(int i=1;i<=n;i++)fb[now][i]+=fb[now][i-1];
        res[now]=fk(L[now],R[now]);
    }
    int Q=read();ll lans=0;
    for(int i=1;i<=Q;i++){
        ll l,r;read(l,r);
        l^=lans;r^=lans;
        printf("%lld\n",lans=ask(l,r));
    }
    return 0;
}
```
:::
