下文认为 $n,m$ 同阶。

填 $0/1$ 的合法方案计数，限制可以表达为一个异或方程组。

不难想到答案就是 $2$ 的这个异或方程组的自由元数量次方（这是因为消元后填数时只有自由元怎么填都可以并且一定存在一组形如全 $0$ 的解）。

但是问题是方程太多了，我们需要考虑减少方程数量。

这个问题看似不好处理，我们考虑一下，假若是在无向图上怎么解决这个问题？

无向图上这是个经典问题，考虑建立一颗 dfs 生成树后，任意一个复杂环都可以通过若干条只经过一条非树边的简单环异或得到，把问题放回到有向图上，不妨以每个点为根都建立一棵外向 dfs 生成树并对于每个生成树考察所有只经过一条非树边的限制，这样做考察了所有只有终点一个交点的两条路径，显然所有相同终点路径对都可以通过若干个这样的路径对组合起来，因此将这些路径对的限制方程做高斯消元（实际上可以用类似线性基插入的办法实现）即可，使用 bitset 优化可以做到 $O(\frac{n^4}{w})$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 414;
int n,m;
int head[maxn],nxt[maxn],to[maxn];
int tot;
void add(int u,int v){
    tot++;
    to[tot]=v;
    nxt[tot]=head[u];
    head[u]=tot;
}
bitset<maxn> d[maxn];
int fa[maxn];
int x[maxn],y[maxn];
void dfs(int u){
    for(int now=head[u];now;now=nxt[now]){
        int v=to[now];
        if(fa[v]==0){
            fa[v]=now;
            dfs(v);
        }
    }
}
int diam;
void ins(bitset<maxn> bit){
    for(int i=m;i>=1;i--){
        if(bit[i]==1){
            if(d[i].count()==0){
                d[i]=bit;
                diam++;
                return ;
            }else bit^=d[i];
        }
    }
}
const int mod = 1e9+7;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        x[i]=u,y[i]=v;
        add(u,v);
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++) fa[j]=0;
        dfs(i);
        for(int j=1;j<=m;j++){
            int u=x[j],v=y[j];
            if((fa[u]==0&&u!=i)||(fa[v]==0&&v!=i)) continue;
            bitset<maxn> bit;
            bit[j]=1;
            while(u!=i) bit[fa[u]]=bit[fa[u]]^1,u=x[fa[u]];
            while(v!=i) bit[fa[v]]=bit[fa[v]]^1,v=x[fa[v]];
            ins(bit);
        }
    }
    int ans=1;
    for(int i=1;i<=m-diam;i++) ans=1ll*ans*2%mod;
    cout<<ans<<'\n';
    return 0;
}
```
