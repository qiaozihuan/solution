## 前言

感觉是妙妙题。

## 题目分析

考虑一个路径长成什么样子，肯定是主体围绕 $1\to i$ 的根链，然后中间可能在边上呆着。

为啥呢，因为一个点的路径一定包含父节点的路径除去最后一步。这个就考虑为啥跳出去不优秀就行。

我们考虑这个外边呆着会在什么情况出现：首先 $u$ 是黑点，$u$ 周围有一个比较近的白点 $f_u$。同时转移到 $v$ 满足以下条件中的一个：1. $f_u$ 可以跳到一个类似性质的**不更远的** $f_v$；2. $f_u$ 也可以直接跳到 $v$ 那就不管了。（前者优先级更高，如果 $v$ 是白点显然 $f_v=v$ 就回到链上了）

当然这个情况也有例外：不存在合法的 $f_v$ 且 $f_u$ 不能覆盖 $v$，这时候无论如何都必须跳到一个黑点，显然这时候只能跳到 $u$ 被迫中转，此时令 $f_v=u$。

时间复杂度 $O(n\log n)$，用线性 RMQ 求 LCA 可能可以做到线性。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=5e5+1,B=19,Inf=0x3f3f3f3f;
int T,n,k,a[N],dfn[N],dtot,st[B][N],dep[N],white[N],f[N],g[N];
string s;
vector<int>e[N];
void clear(){
    dtot=0;
    for(int i=1;i<=n;i++){
        white[i]=0;
        e[i].clear();
    }
    return;
}
void init_st(){
    for(int i=1;i<B;i++){
        memcpy(st[i],st[i-1],sizeof(int)*(n+1));
        for(int j=1;j+(1<<(i-1))<=n;j++)
            if(dfn[st[i][j]]>dfn[st[i-1][j+(1<<(i-1))]])
                st[i][j]=st[i-1][j+(1<<(i-1))];
    }
    return;
}
int qmax(int l,int r){
    int len=__lg(r-l+1),a=st[len][l],b=st[len][r-(1<<len)+1];
    return(dfn[a]<dfn[b]?a:b);
}
int qlca(int u,int v){
    if(u==v)
        return u;
    if(dfn[u]>dfn[v])
        swap(u,v);
    return qmax(dfn[u]+1,dfn[v]);
}
int qdis(int u,int v){
    return dep[u]+dep[v]-2*dep[qlca(u,v)];
}
int dfs_info(int u,int fath){
    int curh=Inf;
    st[0][dfn[u]=(++dtot)]=fath,dep[u]=dep[fath]+1;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        int p=dfs_info(v,u);
        if(p&&dep[p]-dep[u]<curh)
            curh=dep[white[u]=p]-dep[u];
    }
    if(!a[u])
        white[u]=u;
    return white[u];
}
void dp(int u,int fath){
    for(auto v:e[u]){
        if(v==fath)
            continue;
        g[v]=g[u]-(f[u]!=u?a[u]:0)+a[v];
        if(white[v]&&qdis(f[u],white[v])<=k&&qdis(white[v],v)<=qdis(f[u],v))
            f[v]=white[v];
        else if(qdis(f[u],v)<=k)
            f[v]=f[u];
        else
            f[v]=u,g[v]=g[u]+a[v];
        dp(v,u);
    }
    return;
}
void task(){
    clear();
    cin>>n>>k>>s;
    for(int i=2;i<=n;i++)
        a[i]=(s[i-1]-'0')^1;
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v),e[v].push_back(u);
    }
    dfs_info(1,0),init_st();
    f[1]=1,g[1]=0;
    dp(1,0);
    for(int i=2;i<=n;i++)
        print("{} ",g[i]);
    return println("");
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
