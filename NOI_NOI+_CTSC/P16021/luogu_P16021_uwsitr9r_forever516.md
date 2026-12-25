# 题意
自己看。

# 做法
首先，我们考虑将守卫一个一个加入整个图。一开始，整个图只有一个守卫时，显然答案就是最小生成树边权和。

假设我们将这些守卫全部加入后，我们显然是可以选择 $k-1$ 条边断掉（因为每个领地只能被一个守卫巡视）。

贪心的想，肯定是尽量毙掉最大的边更优。但是如果你直接写一个求最短路上最大边的东西会挂。因为这样可能会重复计算边的贡献。

为了避免边的贡献不重复，应该需要用某种顺序去考虑是否断当前边。不难想到 Kruskal 重构树。

从叶子向上考虑，一定不会重复边。但是怎么样保证这一定最优？

唉，你发现为什么不直接在这个树上跑最大费用最大流？具体而言，费用就代表边权，流量就代表守卫数量。

题目输出负一的情况当且仅当整个图无法分成 $k$ 个联通块。最大费用最大流有优先保证有解，再去考虑最优，这样看，最大费用最大流非常对了。

具体实现，就是先建出来重构树，然后建重构树的时候你发现，$x$ 到 $y$ 的最短路上最大权其实就是 $val_{lca(x,y)}$！考虑对于每个点，都向父亲建一个流量为一，边权为零的边，表示这个子树暂时还由当前守卫巡视，同时所有非叶子节点都建一条流量为一，边权为 $w$ 的边，表示一直到这里都是当前守卫巡视，再往上就不是了。

对于每一个联通块的根节点，都建一个向汇点的流量为一，边权正无穷的边，这是为了让流尽可能从根节点出去，此时保证整个联通块流满了，都被守卫所覆盖。

实现细节方面，对于守卫可以巡视的领地，考虑多开一个超级源点，初始源点指向这个超级源点，超级源点指向所有可巡视领地。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=1505,inf=1e18,M=200005;
int n,m,k,s,t,tot,cnt=1,res,ans,cc,hd[N],f[N],d[N],mf[N],pre[N];
bool vis[N];
struct edge{int to,w,nx,c;}e[M];
struct bian{int u,v,w;}g[N*N];
void add(int u,int v,int w,int c){
    e[++cnt]={v,w,hd[u],c},hd[u]=cnt;
    e[++cnt]={u,0,hd[v],-c},hd[v]=cnt;
}
bool bfs(){
    F(i,1,t)d[i]=-inf,vis[i]=0;
    queue<int>q;q.push(s),d[s]=0,mf[s]=inf,vis[s]=1;
    while(!q.empty()){
        int u=q.front();q.pop();vis[u]=0;
        for(int i=hd[u];i;i=e[i].nx){
            auto [v,w,_,c]=e[i];
            if(w>0&&d[v]<d[u]+c){
                d[v]=d[u]+c,pre[v]=i;
                mf[v]=min(mf[u],w);
                if(!vis[v])vis[v]=1,q.push(v);
            }
        }
    }
    return d[t]>-inf;
}
bool cmp(const bian&x,const bian&y){return x.w<y.w;}
int find(int u){return f[u]==u?u:f[u]=find(f[u]);}
void update(){
    res+=mf[t]*d[t],cc+=mf[t];
    int u=t;
    while(u!=s){
        e[pre[u]].w-=mf[t];
        e[pre[u]^1].w+=mf[t];
        u=e[pre[u]^1].to;
    }
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m>>k;
    F(i,1,m)cin>>g[i].u>>g[i].v>>g[i].w;
    F(i,1,n)f[i]=i;
    sort(g+1,g+m+1,cmp);s=n*2+k,t=s+1,tot=n;
    F(i,1,m){
        int x=find(g[i].u),y=find(g[i].v);
        if(x==y)continue;
        f[x]=f[y]=++tot,f[tot]=tot;
        add(x,tot,1,0),add(y,tot,1,0),add(tot,t,1,g[i].w),ans+=g[i].w;
    }
    F(i,1,tot)if(f[i]==i)add(i,t,1,1e9),ans+=1e9;
    F(i,1,k){
        int si,x;cin>>si;
        tot++;add(s,tot,1,0);
        F(j,1,si)cin>>x,add(tot,x,1,0);
    }
    while(bfs())update();
    ans-=res;
    if(ans>=1e9||cc<k)return cout<<"-1",0;
    cout<<ans<<"\n";
    return 0;
}
```
