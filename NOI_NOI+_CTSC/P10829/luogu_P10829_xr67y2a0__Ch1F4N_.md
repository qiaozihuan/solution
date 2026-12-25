简单题。

首先我们考虑这样一件事，在生成新图时，连边的三个点在这之前一定是不联通的，也就是这张图上不能有重边与自环，然后我们从最终状态往前考虑，最后一次连边所涉及的三个点一定构成了一个点双，而且这个点双因为在形成前其内部点不联通，所以形成后这个点双的大小一定是 $3$，毕竟其他点进入点双都必须经过连边前其所在连通块中在这一次连边中涉及的 $1$ 个割点，到了这里就可以考虑建出圆方树，然后你发现新连边产生的方点度数一定为 $3$ 且将其去除后剩下的三个连通块大小（这里的连通块大小不算方点贡献）均为原来的 $\frac{1}{3}$，由于圆方树上方点一定与圆点相邻，所以满足条件的方点至多一个且必定是圆方树重心，而且在割去连的边后对圆方树产生的影响恰好是删除了这个方点以及其连向圆点的边，于是考虑类似点分治的处理即可。

时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
map<int,int> use[maxn];
int n,m;
vector<int> G[maxn],T[maxn<<1];
int stk[maxn],tp,low[maxn],dfn[maxn],dfc;
int cnt;
void Tarjan(int u){
    low[u]=dfn[u]=++dfc;
    stk[++tp]=u;
    for(int v:G[u]){
        if(dfn[v]==0){
            Tarjan(v);
            low[u]=min(low[u],low[v]);
            if(low[v]>=dfn[u]){
                ++cnt;
                for(int x=0;x!=v;tp--){
                    x=stk[tp];
                    T[cnt].push_back(x);
                    T[x].push_back(cnt);
                }
                T[cnt].push_back(u);
                T[u].push_back(cnt);
            }
        }else low[u]=min(low[u],dfn[v]);
    }
}
bool flag;
int vis[maxn<<1];
int sz[maxn<<1];
int sum;
int H;
void dfs(int u,int fa){
    sz[u]=(u<=n);
    int Min=0x3f3f3f3f,Max=0;
    for(int v:T[u]){
        if(v!=fa&&vis[v]==0) dfs(v,u),sz[u]+=sz[v],Min=min(Min,sz[v]),Max=max(Max,sz[v]);
    }
    Min=min(Min,sum-sz[u]);
    Max=max(Max,sum-sz[u]);
    if(u>n){
        if(Min==sum/3&&Max==Min) H=u;
    }
}
void solve(int u,int sm){
    if(sm==1) return ;
    sum=sm;
    H=0;
    dfs(u,0);
    if(H==0){
        flag=true;
        return ;
    }
    vis[H]=1;
    if(sm%3!=0){
        flag=true;
        return ;
    }
    for(int v:T[H]){
        if(vis[v]==0){
            solve(v,sm/3);
            if(flag==true) return;
        }
    }
}
int main(){
    cin>>n>>m;
    cnt=n;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        if(u==v){
            cout<<"ne\n";
            return 0;
        }
        if(use[u][v]==1){
            cout<<"ne\n";
            return 0;
        }
        use[u][v]=use[v][u]=1;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    Tarjan(1);
    for(int i=1;i<=n;i++){
        if(dfn[i]==0){
            cout<<"ne\n";
            return 0;
        }
    }
    solve(1,n);
    cout<<(flag==false?"da\n":"ne\n");
    return 0;
}

```
