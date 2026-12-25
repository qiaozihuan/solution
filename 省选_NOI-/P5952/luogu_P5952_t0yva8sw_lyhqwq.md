# Solution

首先从 $N=1$ 开始考虑

对于两个相邻的格子，在两个格子水位都不超过中间墙的高度时，两个格子是独立的。一旦超过中间墙的高度时，两个格子的水位一定相同，所以可以合并成一个格子，我们的目的就是去将所有的格子合并。

假设我们当前的两个还没有合并的格子，这两个格子的最高水位分别为 $Max_u$ 和 $Max_v$，两个格子之间的墙的高度为 $w$，那么一定有 $Max_u,Max_v\leq w$。所以我们要从低到高考虑每一个墙

根据以上性质，我们可以将墙是为边，格子视为点，做一遍最小生成树即可。

我们记录每个连通块的答案 $ans_i$，假设我们当时考虑到一条边 $u \to v$，边权为 $w$ ，那么新的连通块的答案就是 $(ans_u+w-Max_u)\times(ans_v+w_Max_v)$。

最后还要加上 $[Max_1,H]$ 这部分的答案。

# code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1000005;
const int Mod=1e9+7;
struct edge{
    int u,v,w;
}e[N];
int cnt;
int n,m,h;
int fa[N];
int Max[N],ans[N];
int find(int x){
    return (x==fa[x]?x:fa[x]=find(fa[x]));
}
bool cmp(edge a,edge b){
    return a.w<b.w;
}
int f(int i,int j){
    return (i-1)*m+j;
}
void kruscal(){
    int tot=0;
    for(int i=1;i<=cnt;i++){
        int u=e[i].u,v=e[i].v,w=e[i].w;
        int fu=find(u),fv=find(v);
        if(fu==fv) continue;
        fa[fv]=fu;
        ans[fu]=((ans[fu]+w-Max[fu])%Mod)*((ans[fv]+w-Max[fv])%Mod)%Mod;
        Max[fu]=w;
        tot++;
        if(tot==n*m-1) return;
    }
}
signed main(){
    //freopen("tank3.in","r",stdin);
    //freopen("tank.out","w",stdout);
    scanf("%lld%lld%lld",&n,&m,&h);
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m-1;j++){
            int w;
            scanf("%lld",&w);
            e[++cnt]=(edge){f(i,j),f(i,j+1),w};
        }
    }
    for(int i=1;i<=n-1;i++){
        for(int j=1;j<=m;j++){
            int w;
            scanf("%lld",&w);
            e[++cnt]=(edge){f(i,j),f(i+1,j),w};
        }
    }
    for(int i=1;i<=n*m;i++) fa[i]=i,ans[i]=1;
    sort(e+1,e+1+cnt,cmp);
    kruscal();
    printf("%lld\n",(ans[find(1)]+h-Max[find(1)])%Mod);
    return 0;
}

```
