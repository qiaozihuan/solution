讲一种树上差分+线段树合并的做法。

节点 $i$ 的观察员能观察到某个玩家 $j$ 的条件是：

1. 节点 $i$ 在 $s_j$ 到 $t_j$ 的路径上；
2. $dis(i,s_j)=w_i$。

我们先考虑一种最简单的情况：$s_j$ 为 $t_j$ 的后代。

此时条件2变为：$h_{s_j}-h_i=w_i$，即 $h_{s_j}=h_i+w_i$。

可以在遍历到 $s_j$ 时把 $h_{s_j}$ 加入线段树，在 $i$ 处查询 $h_i+w_i$，再在 $fa(t_j)$ 处减掉贡献就行了。

现在，考虑如何统计另一种： $s_j$ 为 $t_j$ 的祖先。

这种情况稍微有些不同，因为只能在 $t_j$ 处加入线段树，在 $s_j$ 处减掉贡献。

还是写出式子：$h_i-h_{s_j}=w_i$，即 $h_{s_j}=h_i-w_i$。

于是我们就可以在 $t_j$ 处加入 $h_{s_j}$，在 $i$ 处查询 $h_i-w_i$，再在 $fa(s_j)$ 处减掉。

最后，还有 $s_j$ 和 $t_j$ 不构成祖先后代关系的情况。

求出 $L=lca(s_j,t_j)$，在 $s_j$ 和 $t_j$ 处都将对应信息加入线段树，在 $fa(L)$ 处和 $L$ 处分别减掉 $s_j$ 和 $t_j$ 的贡献就可以了。


注意：在 $t_j$ 的式子有所改变，变成了$(h_{s_j}-h_L)+(h_i-h_L)=w_i$，即 $2h_L-h_{s_j}=h_i-w_i$。

第三种情况可以包含前两种，所以我代码就没有分讨，那么这道题到此也就结束了。
```cpp
#include <bits/stdc++.h>
#define PII pair<int,int>
using namespace std;

const int N=3e5+5,M=1e7+5;
struct SGT{
    int ls,rs,sum;
}t[M];
int n,m,UP,tot,ans[N],w[N],h[N],path[N][30],rt1[N],rt2[N];
vector<int>g[N];
vector<PII>diff1[N],diff2[N];

void pre(int u,int fth){
    h[u]=h[fth]+1,path[u][0]=fth;
    for(int i=1;(1<<i)<=h[u];i++)path[u][i]=path[path[u][i-1]][i-1];
    for(int v:g[u])if(v!=fth)pre(v,u);
}

int lca(int x,int y){
    if(x==y)return x;
    if(h[x]>h[y])swap(x,y);
    for(int i=20;i>=0;i--)if(h[x]+(1<<i)<=h[y])y=path[y][i];
    if(x==y)return x;
    for(int i=20;i>=0;i--)if(path[x][i]!=path[y][i])x=path[x][i],y=path[y][i];
    return path[x][0];
}

int go(int x,int k){
    for(int i=20;i>=0;i--)if(k>>i&1)x=path[x][i];
    return x;
}

void up(int u){t[u].sum=t[t[u].ls].sum+t[t[u].rs].sum;}

int merge(int u,int v,int l,int r){
    if(!u||!v)return u|v;
    if(l==r){t[u].sum+=t[v].sum;return u;}
    int mid=(l+r)>>1;
    t[u].ls=merge(t[u].ls,t[v].ls,l,mid);
    t[u].rs=merge(t[u].rs,t[v].rs,mid+1,r);
    up(u);
    return u;
}

void mdf(int &u,int l,int r,int X,int add){
    if(!u)u=++tot;
    if(l==r){t[u].sum+=add;return;}
    int mid=(l+r)>>1;
    if(X<=mid)mdf(t[u].ls,l,mid,X,add);
    else mdf(t[u].rs,mid+1,r,X,add);
    up(u);
}

int qry(int u,int l,int r,int X){
    if(!u)return 0;
    if(l==r)return t[u].sum;
    int mid=(l+r)>>1;
    if(X<=mid)return qry(t[u].ls,l,mid,X);
    else return qry(t[u].rs,mid+1,r,X);
}

void dfs(int u,int fth){
    for(int v:g[u]){
        if(v!=fth){
            dfs(v,u);
            rt1[u]=merge(rt1[u],rt1[v],1,UP);
            rt2[u]=merge(rt2[u],rt2[v],1,UP);
        }
    }
    for(PII i:diff1[u])mdf(rt1[u],1,UP,i.first+n,i.second);
    for(PII i:diff2[u])mdf(rt2[u],1,UP,i.first+n,i.second);
    ans[u]=qry(rt1[u],1,UP,h[u]+w[u]+n)+qry(rt2[u],1,UP,h[u]-w[u]+n);
}

int main(){
    scanf("%d%d",&n,&m);
    for(int i=1;i<n;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        g[u].push_back(v),g[v].push_back(u);
    }
    for(int i=1;i<=n;i++)scanf("%d",&w[i]);
    pre(1,0);
    for(int i=1;i<=m;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        int l=lca(u,v);
        diff1[u].push_back({h[u],1});
        diff1[path[l][0]].push_back({h[u],-1});
        diff2[v].push_back({h[l]-(h[u]-h[l]),1});
        diff2[l].push_back({h[l]-(h[u]-h[l]),-1});
    }
    UP=n<<2;
    dfs(1,0);
    for(int i=1;i<=n;i++)printf("%d ",ans[i]);
    return 0;
}
```
