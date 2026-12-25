首先，如果连接的两个点 $x,y$ 不在同一连通块不能形成便双；本来就在同一个便双内不会对答案造成影响。因此考虑如何处理在同一连通块，但不在同一边双：

直接维护每个点缩在哪个边双连通分量。

一个朴素的想法是，把 $x$ 到 $y$ 路径上每个点所在边双内的点合在一起形成一个新的边双，$O(n^2)$。

考虑边双中两点的任意路径上的点都属于这个边双，因此只需要将 $x$ 到 $y$ 路径上的边双合在一起即可。用并查集维护，时间复杂度 $O(n)$。（因为每个边双会被合并一次，每次操作最多产生一个边双）

代码：

```cpp
#include<cstdio>
#include<vector>
#define N 400005
int n,m,P,u[N],v[N],p[N],dis[N],rp[N],min[N],size[N];
std::vector<int>g[N];
bool ans[N];
int qu(int o){
    if(o-p[o])p[o]=qu(p[o]);
    return p[o];
}
void dfs(int now=1,int pp=0){
    dis[now]=dis[pp]+1;p[now]=now;rp[now]=pp;
    for(int i:g[now])if(i-pp)dfs(i,now);
}
int main(){
    scanf("%d%d%d",&n,&m,&P);
    for(int i=1;i<=n;i++)p[i]=min[i]=i,size[i]=1;
    for(int i=1;i<=m+P;i++){
        scanf("%d%d",&u[i],&v[i]);
        int uu=qu(u[i]),vv=qu(v[i]);
        if(uu-vv)g[u[i]].push_back(v[i]),g[v[i]].push_back(u[i]),p[uu]=vv,ans[i]=1;
    }
    for(int i=1;i<=n;i++)if(!rp[i])dfs(i);
    for(int i=1;i<=m+P;i++){
        if(ans[i]&&i>m)puts("No");
        else if(!ans[i]){
            int uu=qu(u[i]),vv=qu(v[i]),xx=min[uu],yy=min[vv];
            if(uu==vv){if(i>m)printf("%d\n",size[uu]);continue;}
            while(vv-uu){
                p[vv]=uu,size[uu]+=size[vv],min[uu]=dis[xx]<dis[min[uu]]?xx:min[uu];
                min[uu]=dis[yy]<dis[min[uu]]?yy:min[uu];
                if(dis[xx]>dis[yy])vv=qu(rp[xx]),xx=min[vv],p[vv]=uu;
                else vv=qu(rp[yy]),yy=min[vv],p[vv]=uu;
            }
            if(i>m)printf("%d\n",size[uu]);
        }
    }
}
```
