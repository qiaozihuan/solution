## 简述题面

给定一颗树，规定相邻两点必须至少有一个点染色，点 $i$ 染色代价为 $p_i$，有 $m$ 次询问，每次规定两个点（必须/必须不）染色，每次回答此时的最小代价。

## 思路

每个点的可选状态是动态的，考虑动态DP。

先考虑静态情况，设 $f_{u,0/1}$ 表示点 $u$ 是否染色时整个子树的最小染色代价。

依据题意，有：

$$f_{u,0}=\sum_{v} f_{v,1}$$

$$f_{u,1}=\sum_{v} \min(f_{v,0},f_{v,1})$$

对于强制选择，将 $f_{u,0}$ 设为一个极大值，对于强制不选，将 $f_{u,1}$ 设为一个极大值。

再考虑每次修改对于答案的影响。显然只影响父亲到根那条链，那么考虑树链剖分将树拍成一条序列维护。

而为了适应线段树，记 $g_{u,0/1}$ 表示 $u$ 节点的轻儿子全选/随意选时的答案。

那么有：

$$f_{u,0}=f_{v,1}+g_{v,0}$$

$$f_{u,1}=\min(f_{v,0},f_{v,1})+g_{v,1}$$

转成矩阵：

$$\left[\begin{matrix}\infin& g_{u,0}\\g_{u,1}&g_{u,1}\end{matrix}\right]\otimes \left[\begin{matrix}f_{v,0}\\f_{v,1}\end{matrix}\right]=\left[\begin{matrix}f_{u,0}\\f_{u,1}\end{matrix}\right]$$

其中对于 $x\times x$ 的矩阵 $C=A\otimes B$，规定：

$$C_{i,j}=\min_{k=1}^{x} A_{i,k}+B_{k,j}$$

又因为此时 $f$ 作为维护值不可更改，考虑修改 $g$ 来达到强制选/不选的效果。

使用线段树维护即可，复杂度 $O(m\log^2n)$

code:


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
const int V=1e12;
int n,m,c[N];
string s;
int a,x,b,y,u,v,ya,yb;
vector<int> G[N];
struct node{
    int a[3][3];
    node(){
        for(int i=0;i<2;i++)
            for(int j=0;j<2;j++)
                a[i][j]=V;
    }
}f[4*N],g[N],wsr;
int dfn[N],sz[N],son[N],ds[N][2],tp[N],tot,st[N],ed[N],fa[N];
void dfsn(int u,int ft){
    sz[u]=1;
    fa[u]=ft;
    for(int v:G[u]){
        if(v==ft) continue;
        dfsn(v,u);
        sz[u]+=sz[v];
        if(sz[v]>sz[son[u]]) son[u]=v;
    }
}
void dfs(int u,int idl){
    tp[u]=idl;
    st[u]=++tot;
    dfn[tot]=u;
    ed[idl]=tot;
    ds[u][1]=c[u];
    g[u].a[0][1]=0;
    g[u].a[1][0]=g[u].a[1][1]=c[u];
    if(!son[u]) return ;
    dfs(son[u],idl);
    ds[u][0]+=ds[son[u]][1];
    ds[u][1]+=min(ds[son[u]][1],ds[son[u]][0]);
    for(int v:G[u]){
        if(v==son[u]||v==fa[u]) continue;
        dfs(v,v);
        ds[u][0]+=ds[v][1];
        ds[u][1]+=min(ds[v][0],ds[v][1]);
        g[u].a[0][1]+=ds[v][1];
        g[u].a[1][0]+=min(ds[v][0],ds[v][1]);
        g[u].a[1][1]=g[u].a[1][0];
    }
}
node w(node f,node s){
    for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
            wsr.a[i][j]=V;
    for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
            for(int k=0;k<2;k++)
                wsr.a[i][j]=min(wsr.a[i][j],f.a[i][k]+s.a[k][j]);
    return wsr;
}
void push_up(int p){
    f[p]=w(f[p*2],f[p*2+1]);
}
void build(int p,int l,int r){
    if(l==r){
        f[p]=g[dfn[l]];
        return ;
    }
    build(p*2,l,(l+r)/2);
    build(p*2+1,(l+r)/2+1,r);
    push_up(p);
}
void upd(int p,int l,int r,int k){
    if(l==r){
        f[p]=g[dfn[k]];
        return;
    }
    if(k<=(l+r)/2) upd(p*2,l,(l+r)/2,k);
    else upd(p*2+1,(l+r)/2+1,r,k);
    push_up(p);
}
node ans(int p,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr) return f[p];
    if(qr<=(l+r)/2) return ans(p*2,l,(l+r)/2,ql,qr);
    else if(ql>(l+r)/2) return ans(p*2+1,(l+r)/2+1,r,ql,qr);
    else return w(ans(p*2,l,(l+r)/2,ql,qr),ans(p*2+1,(l+r)/2+1,r,ql,qr));
}
void updl(int u){
    node fir,sed;
    int now=u;
    while(now){
        fir=ans(1,1,n,st[tp[now]],ed[tp[now]]);
        upd(1,1,n,st[now]);
        sed=ans(1,1,n,st[tp[now]],ed[tp[now]]);
        now=fa[tp[now]];
        g[now].a[0][1]+=sed.a[1][1]-fir.a[1][1];
        g[now].a[1][0]+=min(sed.a[0][1],sed.a[1][1])-min(fir.a[0][1],fir.a[1][1]);
        g[now].a[1][1]=g[now].a[1][0];
    }
}
void upd_1(int u,int sx){
    g[u].a[1][0]+=sx*V;
    g[u].a[1][1]=g[u].a[1][0];
    updl(u);
}
void upd_2(int u,int sx){
    g[u].a[0][1]+=sx*V;
    updl(u);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>s;
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=1;i<n;i++){
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfsn(1,0);
    dfs(1,1);
    build(1,1,n);
    while(m--){
        cin>>a>>x>>b>>y;
        if(x) upd_2(a,1);
        else upd_1(a,1);
        if(y) upd_2(b,1);
        else upd_1(b,1);
        node answer=ans(1,1,n,st[1],ed[1]);
        int Ans=min(answer.a[0][1],answer.a[1][1]);
        if(Ans>=V) Ans=-1;
        cout<<Ans<<'\n';
        if(x) upd_2(a,-1);
        else upd_1(a,-1);
        if(y) upd_2(b,-1);
        else upd_1(b,-1);
    }
    return 0;
}
```
