首先有解显然两个点 $u,v$ 需要在一个边双联通分量内。

考虑答案能否 $\le X$ 就是判断把所有小于等于 $X$ 的边拿出来建图能否使 $u,v$ 在同一个边双。那么想到按边权从小往大加边，询问就变成了第一次让 $u,v$ 在一个点双时加的边。

可以先跑出最小生成树，再从小往大加其他边，维护一个初始没有边的森林 $T$。加边 $(u,v,w)$ 时，先判断 $u,v$ 是否已经在一个边双内（可以使用并查集维护），不是的话就新建一个点权是 $w$ 的节点 $k$，将 $u,v$ 路径上所有点在 $T$ 中的根的父亲设成 $k$。询问就变成了询问两个点的 LCA 的点权。

这样子做的时间复杂度：最小生成树：$O(m\log m)$，由于并查集至多合并 $n-1$ 次，加边操作只会执行 $O(n)$ 次，是 $O(n^2\alpha(n))$，询问 LCA 为 $O(q\log n)$，总共 $O(m\log m+n^2\alpha(n)+q\log n)$，足以通过这个题。

事实上还可以继续优化，观察时间复杂度的和式，发现瓶颈在于加边的 $n^2$。事实上，可以每次加边后在最小生成树上将 $u,v$ 路径上的点缩成一个点即可。注意这样子的存在细节问题，就是不能真的新开一个点复制节点信息，而应该把生成树看成，在并查集中再多维护一个块内深度最浅点。

将并查集单次操作视为常数，排序使用基数排序，LCA 用 [这个](https://oi-wiki.org/topic/rmq/#%E5%9F%BA%E4%BA%8E%E7%8A%B6%E5%8E%8B%E7%9A%84%E7%BA%BF%E6%80%A7-rmq-%E7%AE%97%E6%B3%95)，可以做到线性。

由于这个题是在模拟赛上写的，这里就只提供 $O(n^2)$ 的代码：

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
#include<utility>
int n,m,fa[1000005],d[1000005],p[1000005],cnt,t[1000005],w,u,v,p2[1000005][22];
bool used[1000005];
std::pair<int,std::pair<int,int>>edge[1000005];
std::vector<int>G[1000005],CH[1000005];
int qup(int x){//if(x>1&&x<9)printf(":%d,%d\n",x,p[x]);
    if(p[x]-x)p[x]=qup(p[x]);
    return p[x];
}
void dfs1(int now=1,int fa=0){//printf("->%d %d\n",now,fa);
    ::fa[now]=fa,d[now]=d[fa]+1;
    for(int i:G[now])if(i-fa)dfs1(i,now);
}
void LINK(int x,int y,int w){//printf("(%d %d)",x,y);fflush(stdout);
    x=qup(x),y=qup(y);//printf("(%d %d)",x,y);fflush(stdout);
    if(x==y)return;
    cnt++,p[x]=p[y]=p[cnt]=cnt,p2[x][0]=p2[y][0]=cnt,t[cnt]=w,CH[cnt].push_back(x),CH[cnt].push_back(y);
}
void link(int a,int b,int vv,int ww){//printf("%d %d\n",a,b);
    if(d[a]<d[b])a^=b^=a^=b;
    while(d[a]>d[b])LINK(a,vv,ww),a=fa[a];
    while(a-b)LINK(a,vv,ww),LINK(b,vv,ww),a=fa[a],b=fa[b];
    LINK(a,vv,ww);//printf("%d %d\n",a,b);
}
void dfs2(int now){//printf("%d %d\n",now,p2[now][0]);
    d[now]=d[p2[now][0]]+1;
    for(int i=1;i<22;i++)p2[now][i]=p2[p2[now][i-1]][i-1];
    for(int i:CH[now])dfs2(i);
}
int lca(int x,int y){
    if(d[x]<d[y])x^=y^=x^=y;
    for(int i=21;~i;i--)if(d[p2[x][i]]>=d[y])x=p2[x][i];
    if(x==y)return x;
    for(int i=21;~i;i--)if(p2[x][i]-p2[y][i])x=p2[x][i],y=p2[y][i];
    return p2[x][0];
}
int main(){
    scanf("%d%d",&n,&m);
    for(int i=1;i<=m;i++){
        scanf("%d%d%d",&u,&v,&w);
        edge[i]={w,{u,v}};
    }
    std::sort(edge+1,edge+m+1);
    for(int i=1;i<=n;i++)p[i]=i;
    for(int i=1;i<=m;i++){
        int u=edge[i].second.first,v=edge[i].second.second;
        int uu=qup(u),vv=qup(v);
        if(uu-vv)p[uu]=vv,G[u].push_back(v),G[v].push_back(u),used[i]=1;//,printf("-<%d\n",i);
    }
    dfs1();
    for(int i=1;i<=n;i++)p[i]=i;cnt=n;
    for(int i=1;i<=m;i++)if(!used[i]){
        int u=edge[i].second.first,v=edge[i].second.second;
        int uu=qup(u),vv=qup(v);
        if(uu-vv)link(u,v,vv,edge[i].first);
    }//return 0;
    scanf("%d",&m);
    for(int i=1;i<=cnt;i++)if(!p2[i][0])dfs2(i);
    while(m--){
        scanf("%d%d",&u,&v);
        if(qup(u)-qup(v)){puts("-1");continue;}
        printf("%d\n",t[lca(u,v)]);
    }
}
```
