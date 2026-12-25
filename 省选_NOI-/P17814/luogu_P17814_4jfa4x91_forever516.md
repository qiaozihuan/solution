DSU on Tree 简单应用。
# 题意
题目清晰，不再赘述。

# 做法
考虑从下面往上做，考虑题目本身就是要高效统计有多少个点对满足 $dis(u,v)\leq k$，并且 $v_u+v_v=2v_{lca}$。这样可以先预处理出所有点的深度，用权值树状数组维护深度（离散化一下）。

假设当前处理到点 $u$，处理的轻子树为 $v$，那只需要枚举 $v$ 中每一个点，然后用树状数组去查即可。算完一个子树，将这个子树所有深度加入树状数组。如果这个 $u$ 子树是重子树，那就不需要清空，否则清空（这就是树上启发式合并啊）。为什么这个对呢？一开始显然这个 $u$ 的重子树已经保留，每次枚举轻子树去查就是保证这条简单路径一定过 $u$，也就是跨子树，这样保证统计的一定是 $lca=u$ 处的贡献。

复杂度分析就是 DSU on Tree 分析出所有点处理复杂度为 $O(\log n)$，每个点需要树状数组维护，因此总时间复杂度为：
$$O(n\log^2 n)$$
说不太清楚，看代码吧。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=1e5+10;
int n,m,val[N],si[N],f[N],d[N],son[N],dfn[N],inv_dfn[N];ll ans=0;
vector<int>g[N],pos[N],t[N];
#define lb(x) (x&(-x))
void dfs1(int u){
    si[u]=1;d[u]=d[f[u]]+1;
    dfn[u]=++dfn[0],inv_dfn[dfn[u]]=u;
    for(int v:g[u]){
        dfs1(v);si[u]+=si[v];
        if(!son[u]||si[son[u]]<si[v])son[u]=v;
    }
}
void add(int u,int k){
    int x=val[u],l=lower_bound(begin(pos[x]),end(pos[x]),d[u])-begin(pos[x])+1;
    for(;l<t[x].size();l+=lb(l))t[x][l]+=k;
}
int ask(int x,int D){
    if(x<0||x>n)return 0;
    int l=upper_bound(begin(pos[x]),end(pos[x]),D)-begin(pos[x]),res=0;
    for(;l;l-=lb(l))res+=t[x][l];
    return res;
}
void addt(int u,int d){
    F(i,dfn[u],dfn[u]+si[u]-1)add(inv_dfn[i],d);
}
void dfs2(int u,bool kp){
    for(int v:g[u]){
        if(v==son[u])continue;
        dfs2(v,0);
    }
    if(son[u])dfs2(son[u],1);
    for(int v:g[u]){
        if(v==son[u])continue;
        F(i,dfn[v],dfn[v]+si[v]-1){
            int y=inv_dfn[i];
            ans+=ask(2*val[u]-val[y],d[u]+m-(d[y]-d[u]));
        }
        addt(v,1);
    }
    add(u,1);
    if(!kp)addt(u,-1);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m;
    F(i,1,n)cin>>val[i];
    F(i,2,n)cin>>f[i],g[f[i]].push_back(i);
    dfs1(1);
    F(i,1,n)pos[val[i]].push_back(d[i]);
    F(i,0,n){
        sort(begin(pos[i]),end(pos[i]));
        pos[i].erase(unique(begin(pos[i]),end(pos[i])),end(pos[i]));
        t[i].resize(pos[i].size()+1);
    }
    dfs2(1,1);
    cout<<ans*2<<"\n";
    return 0;
}
```
