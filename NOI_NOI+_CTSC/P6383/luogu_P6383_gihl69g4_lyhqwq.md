# Solution

神题。

注意到原树 $n$ 号点特殊的性质，我们以 $n$ 号点为根，这棵树满足它的每棵子树中编号最大的节点都是根节点。

删掉原树的 $n-1$ 条边，对应的图 $G$ 上加了 $n-1$ 条边，所以图 $G$ 是一棵树。

接下来考虑一个点 $u$，如果 $u$ 向它的祖先 $v$ 连边，那么一定满足 $u$ 的父边已经被删除，且 $v$ 是 $u$ 的祖先中深度最大的父边被删除的点。

考虑这样一种不合法的方案，$x$ 为 $u$ 到 $v$ 的路径上的点，$y$ 为 $v$ 到根路径上的点。此时 $(x,y)$ 与 $(u,v)$ 两条边存在交叉。若没有交叉， 我们一定可以构造一个合法的排列。

令 $f_{u,i}$ 表示以 $u$ 为根的子树，$u$ 的祖先有 $i$ 个可以与 $u$ 连边，考虑枚举 $u$ 和哪个祖先连边，有 $f_{u,i}=\sum\limits_{j=1}^i\prod\limits_v f_{v,j+1}$。前缀和优化可做到 $O(n^2)$。

# Code
```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=3005;
const int Mod=998244353;
struct edge{
    int v,nxt;
}edge[N<<1];
int head[N],cnt;
int n;
LL f[N][N],g[N][N];
int dep[N];
void addedge(int u,int v){
    edge[++cnt].v=v,edge[cnt].nxt=head[u],head[u]=cnt;
}
void dfs(int u,int fa){
    for(int j=2;j<=dep[u]+1;j++) g[u][j]=1;
    int son=0;
    for(int i=head[u];i;i=edge[i].nxt){
        int v=edge[i].v;
        if(v==fa) continue;
        son++;
        dep[v]=dep[u]+1;
        dfs(v,u);
        for(int j=2;j<=dep[u]+1;j++) g[u][j]=g[u][j]*f[v][j]%Mod;
    }
    if(!son) for(int j=1;j<=dep[u];j++) f[u][j]=j;
    else for(int j=1;j<=dep[u];j++) f[u][j]=(f[u][j-1]+g[u][j+1])%Mod;

}
int main(){
    scanf("%d",&n);
    for(int i=1,u,v;i<n;i++){
        scanf("%d%d",&u,&v);
        addedge(u,v);
        addedge(v,u);
    }
    dfs(n,0);
    LL ans=1;
    for(int i=head[n];i;i=edge[i].nxt){
        int v=edge[i].v;
        if(v==n) continue;
        ans=(ans*f[v][1])%Mod;
    }
    printf("%lld\n",ans);
    return 0;
}

```
