## [[SDOI2013] 刺客信条](https://www.luogu.com.cn/problem/P3296)

> $n$ 个点的树，有点权 $a_i,b_i$，求 $\min_{P}\sum_{i=1}^{n} [a_i\ne b_{P_i}]$，其中 $P$ 为一个 $1$ 到 $n$ 的排列。$n\le 700$。

套路地考虑树形 dp，设 $f(x,y)$ 为令 $x$ 子树与 $y$ 子树匹配的最小花费，值合法当且仅当 $x,y$ 深度相同且 $x$ 子树与 $y$ 子树**同构**。但是对于无根树，我们怎么定义“深度”和“子树”？换根是麻烦的，我们有关键的结论：

- 若有两个重心则断开二者的边并新建一点连接二者，新点必为重心。
- 两棵重心唯一的无根树同构当且仅当以重心为根的有根树同构。

判同构考虑树哈希，提供一种不容易卡掉的哈希函数
$$
h(u)=\left(1+\sum_{v\in son_u} g(h(v))\right)\bmod P
$$
其中 $g$ 为线性映射，可以是 xorshift，$P$ 为固定的模数，可以自然溢出。xorshift 为防止被卡可以一前一后异或两遍一个固定的随机值，详见代码。

按深度枚举 $x,y$，问题转化为找到花费最小的方案使 $x$ 与 $y$ 的儿子**两两匹配**，二分图最小权完美匹配，费用流即可。时间复杂度是玄学的，实际上跑的很快。

自认为代码还是比较清晰的。

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#include<cassert>
#include<queue>
#include<array>
#include<random>
using namespace std;namespace lgh{
#define ll long long
#define ull unsigned long long
#define db double
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
template<class T1,class T2>bool tomin(T1&x,T2&&y){return y<x?x=y,1:0;}
template<class T1,class T2>bool tomax(T1&x,T2&&y){return y>x?x=y,1:0;}

const int maxn=1400+5,maxm=5e5+5,inf=0x3f3f3f3f;

int n,S,T;
vector<int> G[maxn];
bool a[maxn],b[maxn];
int cen,cen2,mx[maxn]{inf},siz[maxn],dep[maxn],fa[maxn],hs[maxn];
vector<int> li[maxn];
int f[maxn][maxn];

unsigned shift(unsigned x){ // xorshift
    static const unsigned msk=random_device()();
    x^=msk;x^=x<<13;x^=x>>7;x^=x<<17;x^=msk;return x;
}

void find(int u,int lst){ // find centroid
    mx[u]=0,siz[u]=1;
    for(auto v:G[u])if(v!=lst){
        find(v,u);
        tomax(mx[u],siz[v]);
        siz[u]+=siz[v];
    }
    tomax(mx[u],n-siz[u]);
    if(mx[u]<mx[cen])cen=u,cen2=0;
    else if(mx[u]==mx[cen])cen2=u;
}

void dfs(int u,int lst){ // preprocessing
    siz[u]=1,dep[u]=dep[lst]+1,fa[u]=lst;
    li[dep[u]].pb(u);
    hs[u]=1;
    for(auto it=G[u].begin();it!=G[u].end();it++)if(*it==lst){
        G[u].erase(it);
        break;
    }
    for(auto v:G[u]){
        dfs(v,u);
        siz[u]+=siz[v];
        hs[u]+=shift(hs[v]);
    }
}

namespace fl{ // mcmf
struct _eg{int pre,v,c,w;}eg[maxm*2];int ei=1,eh[maxn],cur[maxn];
void ea(int u,int v,int c,int w){eg[++ei]={eh[u],v,c,w};eh[u]=ei;}
#define ef(u,v,c,w) (ea(u,v,c,w),ea(v,u,0,-(w)))
int dis[maxn];bool vis[maxn];
bool spfa(){
    fill(dis,&dis[T]+1,inf);fill(vis,&vis[T]+1,0);
    deque<int> q{S};dis[S]=0;
    while(q.size()){
        int u=q.front();
        q.pop_front();
        vis[u]=0;
        for(int e=eh[u];e;e=eg[e].pre){
            auto [_,v,c,w]=eg[e];
            if(c>0&&dis[u]+w<dis[v]){
                dis[v]=dis[u]+w;
                if(!vis[v])vis[v]=1,q.pb(v);
            }
        }
    }return dis[T]!=inf;
}
int dfs(int u,int fl){
    if(u==T)return fl;
    vis[u]=1;int sum=0;
    for(int&e=cur[u];e;e=eg[e].pre){
        auto [_,v,c,w]=eg[e];
        if(vis[v])continue;
        if(c>0&&dis[u]+w==dis[v]){
            int can=dfs(v,min(c,fl));
            if(!can){dis[v]=inf;continue;}
            eg[e].c-=can,eg[e^1].c+=can;
            fl-=can,sum+=can;
            if(!fl)break;
        }
    }
    vis[u]=0;return sum;
}
pii dinic(){
    int F=0,C=0;while(spfa()){
        fill(vis,&vis[T]+1,0);
        copy(eh,&eh[T]+1,cur);
        int can=dfs(S,inf);
        F+=can,C+=can*dis[T];
    }return {F,C};
}
}using fl::ei,fl::eh,fl::ea,fl::dinic;

void main(){
    cin>>n;
    for(int i=2;i<=n;i++){
        int u,v;cin>>u>>v;
        G[u].pb(v),G[v].pb(u);
    }
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=n;i++)cin>>b[i];
    find(1,0);
    if(cen2){ // create new node
        for(auto it=G[cen].begin();it!=G[cen].end();it++)if(*it==cen2){
            G[cen].erase(it);
            break;
        }
        for(auto it=G[cen2].begin();it!=G[cen2].end();it++)if(*it==cen){
            G[cen2].erase(it);
            break;
        }
        n++;
        G[n].pb(cen),G[n].pb(cen2);
        cen=n;
    }
    dfs(cen,0);
    fill(*f,*end(f),inf);
    S=n*2+1,T=S+1;
    for(int d=n;d>=1;d--){ // implement by dep
        for(int i=0;i<li[d].size();i++){
            for(int j=0;j<li[d].size();j++){
                // notice that matching y with x isn't equivalent to maching x with y
                int u=li[d][i],v=li[d][j];
                if(hs[u]!=hs[v])continue;
                if(siz[u]==1){
                    f[u][v]=(a[u]!=b[v]);
                    continue;
                }
                ei=1,fill(eh,&eh[T]+1,0);
                for(auto x:G[u])ef(S,x,1,0);
                for(auto y:G[v])ef(y+n,T,1,0);
                for(auto x:G[u]){
                    for(auto y:G[v]){
                        ef(x,y+n,1,f[x][y]);
                    }
                }
                f[u][v]=dinic().se+(a[u]!=b[v]);
            }
        }
    }
    cout<<f[cen][cen];
}
}
signed main(){
    #ifndef ONLINE_JUDGE
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    #endif
    cin.tie(0)->sync_with_stdio(0);
    signed cse=1;
    // cin>>cse;
    while(cse--)lgh::main();
}
```
