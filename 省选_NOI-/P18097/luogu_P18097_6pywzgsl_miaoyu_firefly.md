# 题解：P18097 [CCPC 2026 长春站] 异或王国

爵士好题，真的，这道题的思路非常顺，只有图论建模会难想一点。

## 题意转化

先把 $A$ 和 $B$ 异或起来，设 $C = A \oplus B$。这样“把 $A$ 变成 $B$”就等价于“把 $C$ 变成全 $0$”；而对 $A$ 的区间取反，也等价于对 $C$ 的同一区间取反。所以下面只考虑 $C$。

## 差分建图

对 $C$ 做异或差分：

$$
D_i = C_i \oplus C_{i-1} \quad (1 \le i \le n+1),
$$

为了防止越界，定义 $C_0 = C_{n+1} = 0$。

一次对区间 $[l,r]$ 取反，在新的差分数组上恰好是把 $D_l$ 和 $D_{r+1}$ 各取反一次。于是问题变成：

> 点 $1 \sim n+1$ 上，第 $i$ 个区间对应一条连接 $L_i$ 和 $R_i+1$ 的边。每条边可以选或不选，选就翻转两个端点的 $D$ 值。目标是让所有 $D$ 都变成 $0$。

图论建模比较难想，差不多是关键点。每条边相当于可以在两端之间“传递一次翻转”。在一个连通块内，选一组边使每个点的翻转次数恰好等于 $D_i$，当且仅当**该连通块内 $D_i=1$ 的点个数为偶数**。因为每次操作翻转两个点，等价于在生成树上把两个 $1$ 配对消掉；若 $1$ 的个数为奇数，无论怎么操作都会剩一个 $1$。

因此：

- 若某个连通块内 $D_i=1$ 的点数为奇数，则原问题无解，所有 $i$ 都输出 `0`。
- 否则原问题有解，接下来只需判断删掉每条边后是否仍然有解。

## 删边的判定

删掉一条边后：

- 如果这条边**不是桥**，图仍然连通，连通块内 $1$ 的个数不变，依然为偶数，所以删掉后仍然有解，输出 `1`。
- 如果这条边**是桥**，它会把原连通块分成两侧。原来整个连通块内 $1$ 的个数是偶数，删桥后两侧各自必须为偶数才能各自消掉；而总数是偶数，所以两侧 $1$ 的个数要么都是偶数，要么都是奇数。
  - 若两侧都是**偶数**：删桥后各自能自洽，仍然有解，输出 `1`。
  - 若两侧都是**奇数**：删桥后任何一侧都无法单独消掉，无解，输出 `0`。

所以对于桥，只需看桥某一侧（子树）内 $D_i=1$ 的个数是否为奇数：奇数则输出 `0`，偶数则输出 `1`。对于非桥，直接输出 `1`。

## 处理步骤

1. 对原图跑 Tarjan，求出所有桥，并标记每个点所属的连通块。若某连通块内 $D_i=1$ 的点数为奇数，直接全输出 `0`。
2. 把每个边双连通分量缩成一个点（即去掉所有桥后剩下的连通块），得到森林。
3. 在森林上做一次 DFS，统计每棵子树的 $D_i=1$ 的个数。对于原图中的每条桥，取它两端缩点后对应的父子关系中的儿子那一侧，判断其子树内 $1$ 的个数奇偶性。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000005, M=1000005;
int n,m,L[M],R[M];
int h[N],ne[M<<1],to[M<<1],e[M<<1],eidx=1;
void adde(int u,int v,int id){to[++eidx]=v;e[eidx]=id;ne[eidx]=h[u];h[u]=eidx;}
int dfn[N],low[N],tim,br[M],cc[N];
void tarjan(int u,int fe,int cid){
    dfn[u]=low[u]=++tim; cc[u]=cid;
    for(int i=h[u];i;i=ne[i]){
        int v=to[i];
        if(e[i]==fe) continue;
        if(!dfn[v]){
            tarjan(v,e[i],cid);
            low[u]=min(low[u],low[v]);
            if(low[v]>dfn[u]) br[e[i]]=1;
        } else low[u]=min(low[u],dfn[v]);
    }
}
int comp[N],idx2;
void dfs2(int u,int c){
    comp[u]=c;
    for(int i=h[u];i;i=ne[i])
        if(!br[e[i]] && !comp[to[i]]) dfs2(to[i],c);
}
int th[N],tne[M<<1],tto[M<<1],tidx;
void addt(int u,int v){tto[++tidx]=v;tne[tidx]=th[u];th[u]=tidx;tto[++tidx]=u;tne[tidx]=th[v];th[v]=tidx;}
int w[N],sub[N],fa[N],vis[N],b[N],D[N];
void dfs3(int u){
    vis[u]=1; sub[u]=w[u];
    for(int i=th[u];i;i=tne[i]){
        int v=tto[i];
        if(vis[v]) continue;
        fa[v]=u; dfs3(v); sub[u]+=sub[v];
    }
}
void solve(){
    scanf("%d%d",&n,&m);
    static char A[N],B[N];
    scanf("%s%s",A+1,B+1);
    for(int i=1;i<=n+1;i++){
        int c1=(i<=n)?((A[i]-'0')^(B[i]-'0')):0;
        int c0=(i>=2)?((A[i-1]-'0')^(B[i-1]-'0')):0;
        D[i]=c1^c0;
    }
    for(int i=1;i<=m;i++){
        scanf("%d%d",&L[i],&R[i]);
        adde(L[i],R[i]+1,i); adde(R[i]+1,L[i],i);
    }
    int cid=0;
    for(int i=1;i<=n+1;i++) if(!dfn[i]) tarjan(i,0,++cid);
    for(int i=1;i<=n+1;i++) if(D[i]) b[cc[i]]++;
    for(int i=1;i<=cid;i++) if(b[i]&1){
        for(int j=0;j<m;j++) putchar('0');
        putchar('\n'); return ;
    }

    for(int i=1;i<=n+1;i++) if(!comp[i]) dfs2(i,++idx2);
    for(int i=1;i<=n+1;i++) if(D[i]) w[comp[i]]++;
    for(int i=1;i<=m;i++) if(br[i]) addt(comp[L[i]],comp[R[i]+1]);
    for(int i=1;i<=idx2;i++) if(!vis[i]){fa[i]=0;dfs3(i);}

    for(int i=1;i<=m;i++){
        char c='1';
        if(br[i]){
            int u=comp[L[i]],v=comp[R[i]+1];
            int son=(fa[u]==v)?u:v;
            if(sub[son]&1) c='0';
        }
        putchar(c);
    }
    putchar('\n');
}
int main(){
    int t;
    cin>>t;
    while(t--){
        solve();
        memset(dfn,0,sizeof dfn);
        memset(h,0,sizeof h);
        memset(comp,0,sizeof comp);
        memset(sub,0,sizeof sub);
        memset(vis,0,sizeof vis);
        memset(b,0,sizeof b);
        memset(th,0,sizeof th);
        memset(w,0,sizeof w);
        memset(br,0,sizeof br);
        eidx=1; tidx=0; idx2=0; tim=0;
    }
}
