求树上路径边权和减去点权 max 的最大值。

路径点权 max 是很难处理的。于是我们考虑从小到大枚举点权 max 为 $v$，用并查集维护所有点权不大于 $v$ 的连通块，每次增大 $v$ 时，点亮权值合法的点并枚举其出边，将合法连通块合并即可。接下来只需考虑如何求所有连通块的直径最大值。

我们知道，在两个连通块合并时，新连通块的直径的端点一定是原来两个连通块的四个直径端点中的某两个。于是在并查集中维护每一个连通块的直径长度及其端点信息，在合并连通块的同时枚举新直径的端点取最大值即可。由于合并过程中各个连通块的直径最大值是单调不降的，因此每次求得新直径长度后，对全局答案 checkmax 即可。

使用倍增或树剖求 LCA 来求两点间距离。复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define int long long
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define qingbai qwq
using namespace std;
typedef long long ll;
const int N=1e6+5,inf=1e18+7,mo=998244353;
const double PI=acos(-1),eps=1e-9;
void read(int &p){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    p=x*w;
}
int n,a[N];
vector<pii>e[N];
pii p[N];
int dis[N],fa[20][N],dep[N],c[N];
int lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    repp(i,18,0)
        if(dep[fa[i][x]]>=dep[y])x=fa[i][x];
    if(x==y)return x;
    repp(i,18,0)
        if(fa[i][x]!=fa[i][y])x=fa[i][x],y=fa[i][y];
    return fa[0][x];
}
int getdis(int x,int y){
    int z=lca(x,y);
    return dis[x]+dis[y]-2ll*dis[z];
}
struct node{
    int x[2],len;
    friend bool operator<(node x,node y){
        return x.len<y.len;
    }
}maxs,ans;
struct bcj{
    node nd[N];
    int fa[N];
    void init(){
        rep(i,1,n)
            fa[i]=i,nd[i]={{i,i},0};
    }
    int find(int x){
        if(x==fa[x])return fa[x];
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y)return;
        fa[y]=x;
        node res=nd[x];
        rep(i,0,1){
            rep(j,0,1){
                node nwd={{nd[x].x[i],nd[y].x[j]},getdis(nd[x].x[i],nd[y].x[j])};
                res=max(res,nwd);
            }
        }
        nd[x]=max(res,nd[y]);
        maxs=max(maxs,nd[x]);
    }
}B;
void dfs(int x,int f){
    fa[0][x]=f;
    rep(i,1,18)
        fa[i][x]=fa[i-1][fa[i-1][x]];
    for(auto j:e[x]){
        if(j.fir==f)continue;
        dep[j.fir]=dep[x]+1,dis[j.fir]=dis[x]+j.sec;
        dfs(j.fir,x);
    }
}
signed main(){
    ans={{0,0},-inf};
    read(n),B.init();
    rep(i,1,n)
        read(a[i]),p[i]=mp(a[i],i);
    rep(i,1,n-1)
        read(c[i]);
    rep(i,1,n-1){
        int w;
        read(w);
        e[i].push_back(mp(c[i],w));
        e[c[i]].push_back(mp(i,w));
    }
    dfs(1,0);
    sort(p+1,p+n+1);
    rep(i,1,n){
        int x=p[i].sec,v=p[i].fir;
        for(auto j:e[x]){
            if(a[j.fir]>v)continue;
            B.merge(x,j.fir);
            ans=max(ans,(node){{maxs.x[0],maxs.x[1]},maxs.len-v});
        }
    }
    printf("%lld %lld\n",ans.x[0],ans.x[1]);
}
```
